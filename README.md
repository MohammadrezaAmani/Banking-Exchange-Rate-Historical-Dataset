<div align="center">

# 🏦 Banking Exchange Rate Historical Dataset
### Retail FX Spreads, Consumer Friction Costs & Systemic Liquidity Indicators

[![Kaggle](https://img.shields.io/badge/Platform-Kaggle-blue?logo=kaggle)]()
[![Files](https://img.shields.io/badge/Files-45_Currencies-2980b9)]()
[![Domain](https://img.shields.io/badge/Domain-Retail_Banking_Economics-34495e)]()
![Date](https://img.shields.io/badge/date-2026--07--04-blue)

*Analyzing the structural friction between interbank FX markets and retail consumer banking rates.*

</div>

## 📖 1. Executive Summary & Market Context
Commercial banks do not trade foreign currencies at the pure interbank rates seen in the wholesale market. To manage inventory risk, cover operational overhead, and generate profit from retail clients, banks apply significant bid-ask spreads. This dataset tracks the historical daily exchange rates offered to retail and corporate clients by commercial banks across 45 major and emerging market currencies.

This data is fundamentally different from free-market FX data. It serves as an essential resource for modeling the true cost of capital for consumers, analyzing banking sector profitability margins, and—most importantly in quantitative finance—acting as a **lagging indicator** to detect systemic liquidity stress within the domestic banking system.

---

## 🗂️ 2. Dataset Architecture & Exhaustive File Inventory

The `bank/` directory contains 45 JSON files, systematically named `bank_[CURRENCY_CODE].json`. These currencies are segmented into two economic tiers to facilitate comparative analysis:

### A. G10 & Advanced Economies (High Liquidity)
These pairs typically exhibit the tightest spreads due to high trading volumes.
*   **Americas:** `bank_usd.json`, `bank_cad.json`
*   **Europe:** `bank_eur.json`, `bank_gbp.json`, `bank_chf.json`, `bank_sek.json`, `bank_nok.json`, `bank_dkk.json`
*   **Asia-Pacific:** `bank_jpy.json`, `bank_aud.json`, `bank_nzd.json`, `bank_sgd.json`, `bank_hkd.json`

### B. Emerging & Frontier Markets (Higher Friction)
These pairs exhibit wider, more volatile spreads, making them excellent proxies for measuring perceived country risk and banking sector caution.
*   **Middle East:** `bank_aed.json`, `bank_sar.json`, `bank_qar.json`, `bank_omr.json`, `bank_kwd.json`, `bank_bhd.json`, `bank_iqd.json` (Iraqi Dinar - high friction), `bank_syp.json` (Syrian Pound - extreme friction).
*   **Asia & Caucasus:** `bank_cny.json`, `bank_krw.json`, `bank_inr.json`, `bank_pkr.json`, `bank_bdt.json`, `bank_myr.json`, `bank_thb.json`, `bank_idr.json`, `bank_gel.json` (Georgian Lari), `bank_amd.json` (Armenian Dram).
*   **Europe & Africa:** `bank_rub.json`, `bank_try.json`, `bank_zar.json`, `bank_lyd.json` (Libyan Dinar).

---

## 🧬 3. Deep Data Schema & Ingestion Logic

The JSON schema remains standardized. However, because this data is used for *spread analysis*, the ingestion pipeline must be perfectly precise in handling the comma-separated numerics and HTML tags to prevent floating-point errors that would destroy spread calculations.

### 🛠️ Advanced Python Ingestion & Spread Dynamics Engine
```python
import json
import pandas as pd
import re

class BankFXIngestor:
    @staticmethod
    def load_bank_data(filepath: str) -> pd.DataFrame:
        with open(filepath, 'r', encoding='utf-8') as f:
            raw = json.load(f)
            
        df = pd.DataFrame(raw['data'], columns=[
            'Open', 'Low', 'High', 'Close', 'Abs_Change', 'Pct_Change', 'Gregorian_Date', 'Jalali_Date'
        ])
        
        # Ultra-robust cleaning
        for col in ['Open', 'Low', 'High', 'Close', 'Abs_Change']:
            df[col] = pd.to_numeric(df[col].astype(str).str.replace(',', '', regex=False), errors='coerce')
            
        df['Pct_Change'] = pd.to_numeric(
            df['Pct_Change'].astype(str).str.replace(r'<[^>]+>', '', regex=True).str.replace('%', ''),
            errors='coerce'
        )
        df['Gregorian_Date'] = pd.to_datetime(df['Gregorian_Date'])
        return df.set_index('Gregorian_Date')

    @staticmethod
    def calculate_rolling_spread_volatility(bank_df: pd.DataFrame, window: int = 20) -> pd.DataFrame:
        """Calculates the volatility of the bank's daily price changes as a proxy for balance sheet stress."""
        bank_df['Abs_Change_Vol'] = bank_df['Abs_Change'].rolling(window=window).std()
        bank_df['Pct_Change_Vol'] = bank_df['Pct_Change'].rolling(window=window).std()
        return bank_df

# Example: Analyze TRY volatility in the banking sector
# try_bank = BankFXIngestor.load_bank_data('bank/bank_try.json')
# try_bank = BankFXIngestor.calculate_rolling_spread_volatility(try_bank)
```

---

## 🔬 4. Advanced Quantitative & Scientific Applications

### A. Lagging Indicator Analysis (Liquidity Stress Detection)
When a currency crashes in the free market, commercial banks are often slow to update their retail rates due to inventory losses and risk management freezes. You can calculate the time-lag (using Cross-Correlation Functions) between the free-market `currency/` data and the `bank/` data. A historically normal lag of 2 hours suddenly stretching to 24 hours is a massive quantitative signal of systemic banking sector liquidity freeze.

### B. Dynamic Spread Volatility Modeling
By calculating the rolling standard deviation of the `Abs_Change` in bank rates, you can build an early-warning system. If a bank's internal FX pricing engine starts showing erratic daily changes (high volatility), it often precedes official devaluations or regulatory interventions.

### C. Consumer FX Hedging Optimization
Build a Machine Learning model (e.g., Random Forest or XGBoost) that predicts the *optimal timing* for retail consumers to exchange currency. The model would ingest macro features (interest rates, inflation) to predict when the bank's spread is about to widen, advising consumers to transact *before* the friction cost increases.

---

## 📚 5. Rigorous Academic Citation

**BibTeX Format:**
```bibtex
@misc{amani_2024_bank,
  author       = {Mohammadreza Amani},
  title        = {Banking Exchange Rate Historical Dataset},
  year         = {2024},
  publisher    = {Kaggle},
  url          = {https://www.kaggle.com/datasets/mohammadrezaamani/banking-exchange-rate-historical-dataset},
  note         = {Covers 45 retail banking FX rates for G10 and emerging market currencies.}
}
```
**APA Format:**
> Amani, M. (2024). *Banking Exchange Rate Historical Dataset* [Data set]. Kaggle. https://www.kaggle.com/datasets/mohammadrezaamani/banking-exchange-rate-historical-dataset

**MLA Format:**
> Amani, Mohammadreza. "Banking Exchange Rate Historical Dataset." *Kaggle*, 2024, www.kaggle.com/datasets/mohammadrezaamani/banking-exchange-rate-historical-dataset.

---

## 👤 6. Author & Contact
**Mohammadreza Amani**  
🔗 [GitHub Profile](https://github.com/MohammadrezaAmani)  
✉️ [more.amani@yahoo.com](mailto:more.amani@yahoo.com)

---
<div align="center">

**⚖️ Disclaimer:** *This dataset is provided for educational, research, and algorithmic backtesting purposes only. While every effort has been made to ensure data quality and consistency, no guarantee is made regarding its completeness or accuracy. This dataset does not constitute financial, investment, or trading advice.*

<br>

**🙏 Acknowledgements:** *The documentation for this project was prepared with the assistance of **Zhipu AI - GLM-4.7**. AI was used to improve the writing, structure, and readability of the documentation, while the dataset, data collection, processing, validation, and maintenance were carried out by the author.*

<br>

*If this dataset saves you hours of data collection or proves useful in your research or projects, please consider giving it an ⭐ on GitHub and an ⬆️ **Upvote** on Kaggle. Your support helps keep the dataset actively maintained and regularly updated.*

</div>
