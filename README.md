import json
from dataclasses import dataclass, asdict
from datetime import datetime, timezone
from typing import List


@dataclass
class SetupEvaluationInput:
    symbol: str
    account_balance: float
    risk_percent: float
    entry_price: float
    stop_loss: float
    take_profit: float
    volume_ratio: float          # e.g. 1.6 means 1.6x average volume
    wick_to_body_ratio: float    # e.g. 0.4 means wick is 0.4x body size
    extension_from_base_pct: float  # % distance from breakout base


@dataclass
class ScyllaVerdict:
    timestamp_utc: str
    symbol: str
    verdict: str                 # PASS, CAUTION, or REJECT
    trap_risk_score: int         # 0 (clean) to 100 (high trap risk)
    risk_reward_ratio: float
    dollar_risk: float
    position_size_units: float
    flags: List[str]
    summary: str


class ScyllaRadarEngine:
    """Evaluates breakout setups for trap signals, R:R quality, and position sizing."""

    def __init__(self, min_rr: float = 2.0, max_risk_pct: float = 2.0) -> None:
        self.min_rr = min_rr
        self.max_risk_pct = max_risk_pct

    def evaluate(self, setup: SetupEvaluationInput) -> ScyllaVerdict:
        if setup.account_balance <= 0:
            raise ValueError("Account balance must be positive.")
        if setup.entry_price <= 0 or setup.stop_loss <= 0 or setup.take_profit <= 0:
            raise ValueError("Prices must be positive numbers.")

        stop_distance = abs(setup.entry_price - setup.stop_loss)
        if stop_distance == 0:
            raise ValueError("Entry price and stop loss cannot be equal.")

        reward_distance = abs(setup.take_profit - setup.entry_price)
        rr_ratio = round(reward_distance / stop_distance, 2)

        effective_risk_pct = min(setup.risk_percent, self.max_risk_pct)
        dollar_risk = round(setup.account_balance * (effective_risk_pct / 100.0), 2)
        position_size = round(dollar_risk / stop_distance, 4)

        trap_score = 0
        flags: List[str] = []

        if setup.risk_percent > self.max_risk_pct:
            trap_score += 20
            flags.append(
                f"Requested risk ({setup.risk_percent}%) exceeds cap ({self.max_risk_pct}%); capped automatically."
            )

        if setup.volume_ratio < 1.2:
            trap_score += 30
            flags.append(f"Weak breakout volume ({setup.volume_ratio}x average); potential liquidity fakeout.")
        elif setup.volume_ratio < 1.5:
            trap_score += 10
            flags.append(f"Moderate volume confirmation ({setup.volume_ratio}x average).")

        if setup.wick_to_body_ratio > 1.2:
            trap_score += 30
            flags.append(f"Heavy rejection wick ({setup.wick_to_body_ratio}x body); stop-hunt or sweep risk.")
        elif setup.wick_to_body_ratio > 0.75:
            trap_score += 15
            flags.append(f"Noticeable upper/lower wick pressure ({setup.wick_to_body_ratio}x body).")

        if setup.extension_from_base_pct > 4.0:
            trap_score += 25
            flags.append(f"Chasing overextended move ({setup.extension_from_base_pct}% from base).")
        elif setup.extension_from_base_pct > 2.5:
            trap_score += 10
            flags.append(f"Slightly extended entry ({setup.extension_from_base_pct}% from base).")

        if rr_ratio < self.min_rr:
            trap_score += 25
            flags.append(f"Unfavorable R:R ({rr_ratio}) below minimum threshold ({self.min_rr}).")

        trap_score = min(100, trap_score)

        if trap_score >= 55 or rr_ratio < 1.3:
            verdict = "REJECT"
            summary = "High trap/risk profile detected. Stand aside and wait for cleaner structure."
        elif trap_score >= 25 or rr_ratio < self.min_rr:
            verdict = "CAUTION"
            summary = "Mixed signals present. Reduce size or require tighter confirmation before entry."
        else:
            verdict = "PASS"
            summary = "Structure, volume, and R:R align within defined risk boundaries."

        if not flags:
            flags.append("Clean breakout metrics with no major trap indicators.")

        return ScyllaVerdict(
            timestamp_utc=datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M:%S UTC"),
            symbol=setup.symbol.upper(),
            verdict=verdict,
            trap_risk_score=trap_score,
            risk_reward_ratio=rr_ratio,
            dollar_risk=dollar_risk,
            position_size_units=position_size,
            flags=flags,
            summary=summary,
        )


def main() -> None:
    engine = ScyllaRadarEngine(min_rr=2.0, max_risk_pct=1.5)

    sample_setup = SetupEvaluationInput(
        symbol="ETHUSDT",
        account_balance=10000.0,
        risk_percent=1.5,
        entry_price=3200.0,
        stop_loss=3120.0,
        take_profit=3400.0,
        volume_ratio=1.8,
        wick_to_body_ratio=0.35,
        extension_from_base_pct=1.2,
    )

    result = engine.evaluate(sample_setup)
    print(json.dumps(asdict(result), indent=2, ensure_ascii=False))


if __name__ == "__main__":
    main()
