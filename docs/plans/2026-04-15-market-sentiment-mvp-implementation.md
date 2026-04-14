# Market Sentiment MVP Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build an MVP pipeline that accepts a stock or crypto asset symbol, gathers mocked price, news, and forum data, scores sentiment, and returns an explainable `Buy`, `Avoid`, or `Short` recommendation.

**Architecture:** Start with a small Python service in `app/` with a pure-function core and fixture-backed tests. Build the ingestion layer as provider interfaces first, use deterministic mock data for the initial milestone, and keep the recommendation logic explainable and testable before connecting real scrapers.

**Tech Stack:** Python, pytest, simple service modules under `app/`, JSON fixtures, optional FastAPI or CLI wrapper after the core pipeline works

---

### Task 1: Create the initial project skeleton

**Files:**
- Create: `app/__init__.py`
- Create: `app/domain/__init__.py`
- Create: `app/services/__init__.py`
- Create: `tests/__init__.py`
- Create: `tests/fixtures/.gitkeep`

**Step 1: Write the failing test**

Create `tests/test_project_structure.py`:

```python
from pathlib import Path


def test_project_structure_exists():
    assert Path("app").exists()
    assert Path("app/domain").exists()
    assert Path("app/services").exists()
    assert Path("tests/fixtures").exists()
```

**Step 2: Run test to verify it fails**

Run: `pytest tests/test_project_structure.py -v`
Expected: FAIL because the directories and files do not exist yet.

**Step 3: Write minimal implementation**

Create the directories and empty package marker files listed above.

**Step 4: Run test to verify it passes**

Run: `pytest tests/test_project_structure.py -v`
Expected: PASS

**Step 5: Commit**

```bash
git add app tests
git commit -m "chore: create initial project structure"
```

### Task 2: Define the domain models

**Files:**
- Create: `app/domain/models.py`
- Create: `tests/domain/test_models.py`

**Step 1: Write the failing test**

Create `tests/domain/test_models.py`:

```python
from app.domain.models import AssetRequest, SignalItem, AnalysisResult


def test_asset_request_stores_symbol_and_asset_type():
    request = AssetRequest(symbol="BTC", asset_type="crypto")
    assert request.symbol == "BTC"
    assert request.asset_type == "crypto"


def test_analysis_result_stores_recommendation_fields():
    result = AnalysisResult(
        asset="TSLA",
        recommendation="Avoid",
        confidence=0.7,
        bullish_signals=["positive deliveries"],
        bearish_signals=["negative sentiment"],
        summary="mixed setup",
    )
    assert result.asset == "TSLA"
    assert result.recommendation == "Avoid"
```

**Step 2: Run test to verify it fails**

Run: `pytest tests/domain/test_models.py -v`
Expected: FAIL with import errors because `app.domain.models` does not exist.

**Step 3: Write minimal implementation**

Create `app/domain/models.py` with dataclasses:

```python
from dataclasses import dataclass


@dataclass
class AssetRequest:
    symbol: str
    asset_type: str


@dataclass
class SignalItem:
    source_type: str
    source_name: str
    sentiment: float
    weight: float
    summary: str


@dataclass
class AnalysisResult:
    asset: str
    recommendation: str
    confidence: float
    bullish_signals: list[str]
    bearish_signals: list[str]
    summary: str
```

**Step 4: Run test to verify it passes**

Run: `pytest tests/domain/test_models.py -v`
Expected: PASS

**Step 5: Commit**

```bash
git add app/domain/models.py tests/domain/test_models.py
git commit -m "feat: add domain models for sentiment analysis"
```

### Task 3: Implement asset normalization

**Files:**
- Create: `app/services/asset_normalizer.py`
- Create: `tests/services/test_asset_normalizer.py`

**Step 1: Write the failing test**

Create `tests/services/test_asset_normalizer.py`:

```python
from app.services.asset_normalizer import normalize_asset


def test_normalize_asset_uppercases_symbol():
    request = normalize_asset("btc", "crypto")
    assert request.symbol == "BTC"
    assert request.asset_type == "crypto"


def test_normalize_asset_rejects_unknown_asset_type():
    try:
        normalize_asset("BTC", "commodity")
    except ValueError as exc:
        assert "asset_type" in str(exc)
    else:
        raise AssertionError("Expected ValueError")
```

**Step 2: Run test to verify it fails**

Run: `pytest tests/services/test_asset_normalizer.py -v`
Expected: FAIL because the normalizer module does not exist.

**Step 3: Write minimal implementation**

Create `app/services/asset_normalizer.py`:

```python
from app.domain.models import AssetRequest


def normalize_asset(symbol: str, asset_type: str) -> AssetRequest:
    normalized_type = asset_type.strip().lower()
    if normalized_type not in {"stock", "crypto"}:
        raise ValueError("asset_type must be 'stock' or 'crypto'")
    return AssetRequest(symbol=symbol.strip().upper(), asset_type=normalized_type)
```

**Step 4: Run test to verify it passes**

Run: `pytest tests/services/test_asset_normalizer.py -v`
Expected: PASS

**Step 5: Commit**

```bash
git add app/services/asset_normalizer.py tests/services/test_asset_normalizer.py
git commit -m "feat: add asset normalization service"
```

### Task 4: Add fixture-backed data providers

**Files:**
- Create: `app/services/providers.py`
- Create: `tests/fixtures/btc_crypto_price.json`
- Create: `tests/fixtures/btc_crypto_news.json`
- Create: `tests/fixtures/btc_crypto_forums.json`
- Create: `tests/services/test_providers.py`

**Step 1: Write the failing test**

Create `tests/services/test_providers.py`:

```python
from app.services.providers import (
    load_price_fixture,
    load_news_fixture,
    load_forum_fixture,
)


def test_price_fixture_loads_records():
    data = load_price_fixture("BTC", "crypto")
    assert data["symbol"] == "BTC"


def test_news_fixture_loads_items():
    data = load_news_fixture("BTC", "crypto")
    assert len(data["items"]) > 0


def test_forum_fixture_loads_items():
    data = load_forum_fixture("BTC", "crypto")
    assert len(data["items"]) > 0
```

**Step 2: Run test to verify it fails**

Run: `pytest tests/services/test_providers.py -v`
Expected: FAIL because the provider functions and fixtures do not exist.

**Step 3: Write minimal implementation**

- Create simple JSON fixtures for BTC crypto price, news, and forum samples.
- Create `app/services/providers.py` to load the fixture JSON by asset symbol and type.

Example implementation:

```python
import json
from pathlib import Path


FIXTURE_DIR = Path("tests/fixtures")


def _load_fixture(name: str) -> dict:
    return json.loads((FIXTURE_DIR / name).read_text())


def load_price_fixture(symbol: str, asset_type: str) -> dict:
    return _load_fixture(f"{symbol.lower()}_{asset_type}_price.json")


def load_news_fixture(symbol: str, asset_type: str) -> dict:
    return _load_fixture(f"{symbol.lower()}_{asset_type}_news.json")


def load_forum_fixture(symbol: str, asset_type: str) -> dict:
    return _load_fixture(f"{symbol.lower()}_{asset_type}_forums.json")
```

**Step 4: Run test to verify it passes**

Run: `pytest tests/services/test_providers.py -v`
Expected: PASS

**Step 5: Commit**

```bash
git add app/services/providers.py tests/fixtures tests/services/test_providers.py
git commit -m "feat: add fixture-backed market data providers"
```

### Task 5: Implement sentiment scoring

**Files:**
- Create: `app/services/sentiment.py`
- Create: `tests/services/test_sentiment.py`

**Step 1: Write the failing test**

Create `tests/services/test_sentiment.py`:

```python
from app.services.sentiment import score_text_sentiment


def test_positive_text_scores_above_zero():
    assert score_text_sentiment("strong growth and positive outlook") > 0


def test_negative_text_scores_below_zero():
    assert score_text_sentiment("fraud concerns and heavy losses") < 0
```

**Step 2: Run test to verify it fails**

Run: `pytest tests/services/test_sentiment.py -v`
Expected: FAIL because the sentiment module does not exist.

**Step 3: Write minimal implementation**

Create a simple keyword-based scorer first:

```python
POSITIVE_WORDS = {"growth", "positive", "beat", "bullish", "strong"}
NEGATIVE_WORDS = {"fraud", "loss", "losses", "bearish", "risk"}


def score_text_sentiment(text: str) -> float:
    tokens = text.lower().split()
    score = 0
    for token in tokens:
        if token in POSITIVE_WORDS:
            score += 1
        if token in NEGATIVE_WORDS:
            score -= 1
    return float(score)
```

**Step 4: Run test to verify it passes**

Run: `pytest tests/services/test_sentiment.py -v`
Expected: PASS

**Step 5: Commit**

```bash
git add app/services/sentiment.py tests/services/test_sentiment.py
git commit -m "feat: add baseline sentiment scoring"
```

### Task 6: Implement the signal engine

**Files:**
- Create: `app/services/signal_engine.py`
- Create: `tests/services/test_signal_engine.py`

**Step 1: Write the failing test**

Create `tests/services/test_signal_engine.py`:

```python
from app.domain.models import SignalItem
from app.services.signal_engine import build_recommendation


def test_build_recommendation_returns_buy_for_positive_weighted_score():
    result = build_recommendation(
        "BTC",
        [
            SignalItem("news", "Reuters", 0.8, 0.6, "positive news"),
            SignalItem("forum", "Reddit", 0.4, 0.2, "bullish comments"),
        ],
    )
    assert result.recommendation == "Buy"


def test_build_recommendation_returns_short_for_negative_weighted_score():
    result = build_recommendation(
        "TSLA",
        [
            SignalItem("news", "Bloomberg", -0.9, 0.7, "negative news"),
            SignalItem("forum", "Reddit", -0.6, 0.2, "bearish comments"),
        ],
    )
    assert result.recommendation == "Short"
```

**Step 2: Run test to verify it fails**

Run: `pytest tests/services/test_signal_engine.py -v`
Expected: FAIL because the signal engine does not exist.

**Step 3: Write minimal implementation**

Create `app/services/signal_engine.py`:

```python
from app.domain.models import AnalysisResult, SignalItem


def build_recommendation(asset: str, signals: list[SignalItem]) -> AnalysisResult:
    weighted_score = sum(item.sentiment * item.weight for item in signals)
    if weighted_score > 0.2:
        recommendation = "Buy"
    elif weighted_score < -0.2:
        recommendation = "Short"
    else:
        recommendation = "Avoid"

    bullish = [item.summary for item in signals if item.sentiment > 0][:3]
    bearish = [item.summary for item in signals if item.sentiment < 0][:3]

    return AnalysisResult(
        asset=asset,
        recommendation=recommendation,
        confidence=min(abs(weighted_score), 1.0),
        bullish_signals=bullish,
        bearish_signals=bearish,
        summary=f"Weighted score: {weighted_score:.2f}",
    )
```

**Step 4: Run test to verify it passes**

Run: `pytest tests/services/test_signal_engine.py -v`
Expected: PASS

**Step 5: Commit**

```bash
git add app/services/signal_engine.py tests/services/test_signal_engine.py
git commit -m "feat: add recommendation signal engine"
```

### Task 7: Build the end-to-end asset analysis service

**Files:**
- Create: `app/services/analyzer.py`
- Create: `tests/services/test_analyzer.py`

**Step 1: Write the failing test**

Create `tests/services/test_analyzer.py`:

```python
from app.services.analyzer import analyze_asset


def test_analyze_asset_returns_analysis_result():
    result = analyze_asset("BTC", "crypto")
    assert result.asset == "BTC"
    assert result.recommendation in {"Buy", "Avoid", "Short"}
```

**Step 2: Run test to verify it fails**

Run: `pytest tests/services/test_analyzer.py -v`
Expected: FAIL because the analyzer does not exist.

**Step 3: Write minimal implementation**

Create `app/services/analyzer.py` that:

- normalizes the asset
- loads price, news, and forum fixtures
- scores text items into `SignalItem` entries
- passes the signals into `build_recommendation`

Keep the implementation small and deterministic.

**Step 4: Run test to verify it passes**

Run: `pytest tests/services/test_analyzer.py -v`
Expected: PASS

**Step 5: Commit**

```bash
git add app/services/analyzer.py tests/services/test_analyzer.py
git commit -m "feat: add end-to-end asset analysis service"
```

### Task 8: Expose the MVP through a CLI entrypoint

**Files:**
- Create: `app/main.py`
- Create: `tests/test_main.py`

**Step 1: Write the failing test**

Create `tests/test_main.py`:

```python
from app.main import main


def test_main_returns_serializable_payload():
    payload = main("BTC", "crypto")
    assert payload["asset"] == "BTC"
    assert payload["recommendation"] in {"Buy", "Avoid", "Short"}
```

**Step 2: Run test to verify it fails**

Run: `pytest tests/test_main.py -v`
Expected: FAIL because `app.main` does not exist.

**Step 3: Write minimal implementation**

Create `app/main.py`:

```python
from dataclasses import asdict

from app.services.analyzer import analyze_asset


def main(symbol: str, asset_type: str) -> dict:
    return asdict(analyze_asset(symbol, asset_type))
```

**Step 4: Run test to verify it passes**

Run: `pytest tests/test_main.py -v`
Expected: PASS

**Step 5: Commit**

```bash
git add app/main.py tests/test_main.py
git commit -m "feat: add CLI-ready analysis entrypoint"
```

### Task 9: Document local setup and execution

**Files:**
- Modify: `README.md`
- Create: `requirements.txt`

**Step 1: Write the failing test**

Create a checklist test in `tests/test_readme_bootstrap.py`:

```python
from pathlib import Path


def test_readme_mentions_local_run_command():
    readme = Path("README.md").read_text(encoding="utf-8")
    assert "python -m app.main" in readme
```

**Step 2: Run test to verify it fails**

Run: `pytest tests/test_readme_bootstrap.py -v`
Expected: FAIL because the run command is not documented yet.

**Step 3: Write minimal implementation**

- Add `pytest` and any required package pins to `requirements.txt`.
- Extend `README.md` with setup, install, and run instructions.

**Step 4: Run test to verify it passes**

Run: `pytest tests/test_readme_bootstrap.py -v`
Expected: PASS

**Step 5: Commit**

```bash
git add README.md requirements.txt tests/test_readme_bootstrap.py
git commit -m "docs: add local setup instructions for mvp"
```

### Task 10: Run the full MVP test suite

**Files:**
- Modify: `README.md` if test commands are missing

**Step 1: Write the failing test**

No new code test is needed. This task validates the whole implementation.

**Step 2: Run test to verify current status**

Run: `pytest tests -v`
Expected: all tests PASS

**Step 3: Write minimal implementation**

If any tests fail, fix the smallest possible issue and rerun the suite.

**Step 4: Run test to verify it passes**

Run: `pytest tests -v`
Expected: PASS

**Step 5: Commit**

```bash
git add -u
git commit -m "test: verify complete market sentiment mvp flow"
```
