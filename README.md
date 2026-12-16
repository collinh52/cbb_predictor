# 🏀 College Basketball Predictor (CBB Predictor)

[![Test Status](https://github.com/yourusername/cbb_predictor/actions/workflows/test.yml/badge.svg)](https://github.com/yourusername/cbb_predictor/actions/workflows/test.yml)
[![Python Version](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A sophisticated college basketball prediction system with **68.96% backtested accuracy** using advanced statistical methods and machine learning techniques.

## ✨ Key Features

### 🎯 Advanced Rating System (Phase 3D)
- **Fixed Home Court Advantage**: 0-4 point realistic range (vs. previous 5.0 cap)
- **Road Warrior Bonus**: Teams performing better away from home get +0-3 points
- **Pace Adjustment**: Tempo-free ratings (points per 100 possessions)
- **Pythagorean Expectation**: Identifies lucky/unlucky teams with regression
- **Enhanced Neutral Court Detection**: 248 games detected (vs. 0 before)

### 📊 Comprehensive Data & APIs
- **5,889+ games** from ESPN API across **372 D1 teams**
- **Real-time predictions** using live ESPN data
- **Betting line integration** via The Odds API
- **Prediction tracking** with accuracy monitoring

### 🔬 Rigorous Validation
- **68.96% backtested accuracy** on 2024-25 season
- **Three validation methods**: Last season, rolling, and cross-validation
- **Statistical significance testing** (p < 0.05 vs. random guessing)
- **Historical accuracy tracking** with confidence intervals

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/yourusername/cbb_predictor.git
cd cbb_predictor

# Install dependencies
pip install -r requirements.txt

# Install Playwright browser binaries (for KenPom login)
python -m playwright install chromium

# Set up environment variables
cp .env.example .env
# Edit .env with your API keys

# View current team ratings
python scripts/show_team_ratings_v3.py

# Generate today's predictions
python scripts/predict_today.py

# Validate accuracy
python validation/run_all_backtests.py
```

## 📈 Performance Metrics

### Backtested Accuracy: **68.96%**
- **Tested on**: 1,849 predictions from 2024-25 season
- **High confidence** (>10 pt margin): **94.7%** accuracy
- **Medium confidence** (5-10 pt margin): **79.9%** accuracy
- **Statistically significant**: p < 0.05 vs. random guessing

<!-- ACCURACY_STATS_START -->

### 🎯 Live ATS Prediction Tracking

**Last Updated**: December 15, 2026 at 11:56 PM

![ATS Accuracy](https://img.shields.io/badge/ATS_Record-50.4%25-yellowgreen)

#### 🏆 Rolling ATS Performance

| Timeframe | ATS Record | Accuracy |
|-----------|------------|----------|
| **Latest** (2026-12-14) | 1-0 | **100.0%** |
| **Last 7 Days** | 14-14 | **50.0%** |
| **Last 30 Days** | 66-66 | **50.0%** |
| **All-Time** | 846-833 | **50.4%** |

**Over/Under Accuracy**: 52.1%

#### 🎯 Accuracy by Confidence (ATS)

| Confidence | Record | Accuracy |
|------------|--------|----------|
| **50%+** | 294-284 | **50.9%** |
| **60%+** | 144-128 | **52.9%** |
| **70%+** | 57-49 | **53.8%** |
| **80%+** | 23-18 | **56.1%** |

#### 🏀 ATS Accuracy by Conference

| Conference | Record | Accuracy |
|------------|--------|----------|
| Big South | 28-9 | **75.7%** |
| Mountain West | 49-29 | **62.8%** |
| United Athletic | 23-15 | **60.5%** |
| West Coast | 30-21 | **58.8%** |
| Patriot League | 17-12 | **58.6%** |
| Southern | 26-19 | **57.8%** |
| Atlantic Coast | 61-49 | **55.5%** |
| Summit League | 17-14 | **54.8%** |
| Missouri Valley | 29-25 | **53.7%** |
| Mid-Eastern Athletic | 23-20 | **53.5%** |
| Ohio Valley | 27-24 | **52.9%** |
| Southwestern Athletic | 26-24 | **52.0%** |
| Atlantic 10 | 44-41 | **51.8%** |
| Big 12 | 57-54 | **51.4%** |
| Southland | 24-23 | **51.1%** |
| Mid-American | 38-37 | **50.7%** |
| America East | 19-19 | **50.0%** |
| Big East | 33-34 | **49.3%** |
| Southeastern | 60-62 | **49.2%** |
| Conference USA | 27-29 | **48.2%** |
| Big West | 28-32 | **46.7%** |
| Metro | 27-32 | **45.8%** |
| Big Ten | 60-73 | **45.1%** |
| Sun Belt | 27-34 | **44.3%** |
| Northeast | 15-19 | **44.1%** |
| Atlantic Sun | 26-33 | **44.1%** |
| Horizon League | 19-25 | **43.2%** |
| Coastal Athletic Association | 25-34 | **42.4%** |
| Ivy League | 12-17 | **41.4%** |
| Big Sky | 22-35 | **38.6%** |
| American | 25-42 | **37.3%** |

> *A game counts for a conference if either team is a member.*

#### Combined Statistics

- **Total Predictions**: 1679
- **Overall Winner Accuracy**: 50.4%

#### 📅 Predictions for Today (2026-12-15)

| Matchup | Spread Pick | Total Pick | Confidence |
|---------|-------------|------------|------------|
| Florida A&M Rattlers @ Saint Louis Billikens | **AWAY** (+41.0) | **UNDER** (159.5) | 82% |
| Delaware St Hornets @ UConn Huskies | **AWAY** (+42.5) | **UNDER** (139.5) | 90% |
| Campbell Fighting Camels @ Duke Blue Devils | **AWAY** (+32.5) | **UNDER** (150.0) | 62% |
| Weber State Wildcats @ BYU Cougars | **AWAY** (+34.0) | **UNDER** (171.0) | 76% |
| Incarnate Word Cardinals @ Texas Tech Red Raiders | **AWAY** (+35.0) | **OVER** (138.5) | 68% |
| North Carolina Central Eagles @ High Point Panthers | **AWAY** (+30.5) | **OVER** (146.5) | 54% |
| Sam Houston St Bearkats @ Omaha Mavericks | **HOME** (+5.5) | **UNDER** (152.0) | 84% |
| Central Connecticut St Blue Devils @ VCU Rams | **AWAY** (+28.5) | **OVER** (138.5) | 72% |
| Morgan St Bears @ Maryland Terrapins | **AWAY** (+31.5) | **UNDER** (151.0) | 72% |
| Middle Tennessee Blue Raiders @ Auburn Tigers | **AWAY** (+22.5) | **OVER** (144.0) | 71% |
| Mt. St. Mary's Mountaineers @ Creighton Bluejays | **AWAY** (+32.0) | **UNDER** (151.5) | 87% |
| Stony Brook Seawolves @ Ohio State Buckeyes | **AWAY** (+20.0) | **OVER** (143.0) | 55% |
| Youngstown St Penguins @ Ole Miss Rebels | **AWAY** (+27.0) | **UNDER** (146.0) | 56% |
| Miss Valley St Delta Devils @ Mississippi St Bulldogs | **AWAY** (+32.5) | **OVER** (146.0) | 57% |
| UC San Diego Tritons @ St. Thomas (MN) Tommies | **AWAY** (+6.0) | **UNDER** (156.5) | 95% |
| Mercer Bears @ New Mexico Lobos | **AWAY** (+22.5) | **UNDER** (161.5) | 64% |
| Austin Peay Governors @ Seattle Redhawks | **AWAY** (+14.0) | **UNDER** (146.5) | 49% |
| Drexel Dragons @ Pittsburgh Panthers | **AWAY** (+20.5) | **UNDER** (136.0) | 77% |
| Cal Poly Mustangs @ Colorado Buffaloes | **AWAY** (+16.5) | **OVER** (157.0) | 81% |
| Indiana St Sycamores @ UIC Flames | **AWAY** (+11.5) | **OVER** (139.5) | 57% |
| Jackson St Tigers @ Tulsa Golden Hurricane | **AWAY** (+24.0) | **OVER** (146.5) | 90% |
| Gardner-Webb Bulldogs @ Wake Forest Demon Deacons | **AWAY** (+28.0) | **OVER** (149.0) | 55% |
| East Texas A&M Lions @ Central Arkansas Bears | **AWAY** (+12.0) | **UNDER** (143.0) | 62% |
| Iona Gaels @ Charlotte 49ers | **AWAY** (+13.0) | **OVER** (134.5) | 77% |
| UNC Greensboro Spartans @ Seton Hall Pirates | **AWAY** (+22.5) | **OVER** (136.0) | 59% |
| Northern Kentucky Norse @ East Tennessee St Buccaneers | **HOME** (-7.0) | **OVER** (144.5) | 67% |
| UT Rio Grande Valley Vaqueros @ Dayton Flyers | **AWAY** (+13.0) | **UNDER** (140.0) | 61% |
| Clemson Tigers @ South Carolina Gamecocks | **HOME** (-3.5) | **UNDER** (135.5) | 57% |
| Delaware Blue Hens @ Duquesne Dukes | **AWAY** (+8.0) | **OVER** (135.0) | 65% |
| North Carolina Tar Heels @ NC State Wolfpack | **HOME** (-1.5) | **OVER** (151.5) | 67% |
| Milwaukee Panthers @ Arkansas-Little Rock Trojans | **HOME** (-4.0) | **UNDER** (151.0) | 53% |
| Siena Saints @ Monmouth Hawks | **HOME** (+5.5) | **UNDER** (167.5) | 63% |
| Pacific Tigers @ New Mexico St Aggies | **AWAY** (+1.0) | **OVER** (135.5) | 13% |
| North Alabama Lions @ Morehead St Eagles | **HOME** (+1.0) | **UNDER** (151.0) | 39% |
| Drake Bulldogs @ Evansville Purple Aces | **HOME** (+3.5) | **OVER** (144.0) | 2% |

> 📈 *ATS = Against The Spread (with Vegas lines). Updated daily via GitHub Actions.*

<!-- ACCURACY_STATS_END -->

<!-- RANKINGS_START -->

### 🏆 Top 25 Team Rankings

*Updated: December 15, 2026*

| Rank | Team | Record | Rating | Off | Def |
|------|------|--------|--------|-----|-----|
| 1 | Michigan Wolverines | 31-3 | +29.0 | 70.3 | 41.4 |
| 2 | Arizona Wildcats | 32-2 | +27.6 | 68.6 | 40.9 |
| 3 | Duke Blue Devils | 32-2 | +26.5 | 64.6 | 38.0 |
| 4 | Illinois Fighting Illini | 24-8 | +25.4 | 67.0 | 42.1 |
| 5 | Iowa State Cyclones | 27-7 | +25.3 | 64.9 | 39.9 |
| 6 | Florida Gators | 26-7 | +24.8 | 66.6 | 42.2 |
| 7 | Louisville Cardinals | 23-10 | +24.0 | 67.3 | 43.7 |
| 8 | Alabama Crimson Tide | 23-9 | +23.7 | 72.5 | 48.8 |
| 9 | Gonzaga Bulldogs | 30-3 | +23.5 | 64.4 | 40.9 |
| 10 | Houston Cougars | 28-6 | +23.4 | 60.7 | 37.2 |
| 11 | Arkansas Razorbacks | 26-8 | +23.4 | 71.0 | 47.6 |
| 12 | Purdue Boilermakers | 27-8 | +23.3 | 65.1 | 41.8 |
| 13 | Vanderbilt Commodores | 26-8 | +22.8 | 67.5 | 44.7 |
| 14 | St. John's Red Storm | 28-6 | +22.5 | 65.0 | 42.5 |
| 15 | UConn Huskies | 29-5 | +22.1 | 62.0 | 39.9 |
| 16 | BYU Cougars | 23-11 | +22.1 | 67.9 | 45.8 |
| 17 | Michigan State Spartans | 25-7 | +21.6 | 62.7 | 41.1 |
| 18 | Tennessee Volunteers | 22-11 | +21.5 | 62.2 | 41.1 |
| 19 | Texas Tech Red Raiders | 22-10 | +21.4 | 64.5 | 43.1 |
| 20 | Kansas Jayhawks | 23-10 | +21.4 | 62.8 | 41.4 |
| 21 | Wisconsin Badgers | 24-10 | +21.0 | 67.3 | 46.3 |
| 22 | Virginia Cavaliers | 29-5 | +20.8 | 63.3 | 42.5 |
| 23 | Georgia Bulldogs | 22-10 | +20.7 | 69.0 | 48.6 |
| 24 | Kentucky Wildcats | 21-13 | +20.6 | 64.3 | 43.9 |
| 25 | Nebraska Cornhuskers | 26-6 | +20.5 | 61.2 | 40.7 |

> *Rankings based on tempo-free efficiency ratings with strength of schedule adjustment.*

<!-- RANKINGS_END -->

### Real-World Application
- **Daily predictions** with confidence scores
- **Betting line integration** for spread/total picks
- **Historical tracking** of prediction accuracy
- **Risk management** with variance-based confidence

## 📁 Project Structure

```
cbb_predictor/
├── src/                          # Core source code
│   ├── api.py                   # FastAPI backend
│   ├── predictor.py             # Main prediction engine
│   ├── ukf_model.py             # Unscented Kalman Filter
│   ├── data_collector.py        # API data collection
│   ├── espn_collector.py        # ESPN API integration
│   ├── odds_collector.py        # The Odds API integration
│   ├── feature_calculator.py    # Feature engineering
│   ├── database.py              # Database models (SQLAlchemy)
│   ├── hybrid_predictor.py      # UKF + ML hybrid model
│   ├── ml_model.py              # Neural network model
│   ├── ml_features.py           # ML feature engineering
│   ├── accuracy_tracker.py      # Accuracy tracking
│   └── team_name_mapping.py     # Team name reconciliation
├── scripts/                      # Utility scripts
│   ├── show_team_ratings_v3.py  # Display team ratings
│   ├── predict_today.py         # Today's game predictions
│   ├── populate_season.py       # Populate database with season data
│   ├── setup_and_train.py       # Database setup + training
│   ├── daily_collect_odds.py    # Odds collection (GitHub Actions)
│   ├── daily_check_results.py   # Results checking (GitHub Actions)
│   ├── update_readme_accuracy.py # README accuracy updates
│   └── test_odds_api.py         # Test Odds API integration
├── validation/                   # Backtesting & validation
│   ├── backtest_option1_last_season.py
│   ├── backtest_option2_rolling.py
│   ├── backtest_option3_cross_validation.py
│   └── run_all_backtests.py
├── docs/                         # Documentation
│   ├── ARCHITECTURE.md          # Technical architecture
│   ├── STATUS.md                # Development status
│   ├── DEVELOPMENT_HISTORY.md   # Historical development notes
│   └── backtest_results/        # Historical backtest outputs
├── data/                         # Data storage
│   ├── cache/                   # API response cache
│   └── models/                  # Trained ML models
├── static/                       # Web frontend assets
├── templates/                    # HTML templates
├── config.py                     # Configuration
├── requirements.txt              # Python dependencies
├── basketball_predictor.db       # SQLite database
└── .env                          # API keys (not in git)
```

## Quick Start

### 1. Installation

```bash
# Clone or navigate to project
cd "Cursor Test"

# Install dependencies
pip install -r requirements.txt

# Set up API keys in .env
echo 'BASKETBALL_API_KEY="your_sportsdata_key"' > .env
echo 'THE_ODDS_API_KEY="your_odds_api_key"' >> .env
```

### 2. View Team Ratings

```bash
python scripts/show_team_ratings_v3.py
```

**Output**: All 372 D1 teams ranked with Phase 1 enhanced ratings

### 3. Get Today's Predictions

```bash
python scripts/predict_today.py
```

**Output**: Today's games with predicted scores, spreads, and totals

### 4. Validate System Accuracy

```bash
python validation/run_all_backtests.py
```

**Output**: Comprehensive accuracy report from 3 validation methods

## Rating Algorithm

### Phase 1 Enhancements (Implemented)

1. **Home Court Advantage (±3.5 points)**
   - Road wins valued more than home wins
   - Adjusts opponent strength based on venue

2. **Margin of Victory (diminishing returns)**
   - Blowout wins count more than squeakers
   - Logarithmic scaling prevents running up score
   - 20-point win ≈ 13.5 adjusted points

3. **Recency Weighting (98% decay)**
   - Recent games weighted more heavily
   - Captures momentum and team improvement
   - Most recent game = 1.0x, 10 games ago = 0.82x

### Current Performance

- **Rating Spread**: +73.0 (Michigan) to -56.8 (worst)
- **Estimated Accuracy**: ~57% ATS (validation pending)
- **Comparison**: KenPom ~58-60%, BartTorvik ~57-59%

### Top 5 Teams (Phase 1 Enhanced)

1. Michigan (14-1) - +73.0 🔥
2. Alabama (11-5) - +64.0 🔥 (toughest schedule)
3. Iowa State (16-0) - +62.2 🔥
4. Purdue (15-1) - +61.7 🔥
5. Arizona (16-0) - +61.6 🔥

## API Endpoints

Start the web server:
```bash
uvicorn src.api:app --reload
```

Available endpoints:
- `GET /` - Web interface
- `GET /api/games/today` - Today's games
- `GET /api/predictions/{game_id}` - Game prediction
- `GET /api/predictions/accuracy` - Overall accuracy
- `GET /api/models/versions` - Model versions

## Validation Methods

### Option 1: Last Season Validation
Tests on 2024-25 season (different season = true out-of-sample)

### Option 2: Rolling Validation
Tests on recent 2025-26 games (realistic real-world scenario)

### Option 3: Cross-Validation
5-fold cross-validation with confidence intervals (most rigorous)

**Run all three:**
```bash
python validation/run_all_backtests.py
```

## Configuration

Edit `config.py` for:
- API keys and endpoints
- UKF parameters (process/measurement noise)
- Feature calculation weights
- Database settings
- ML model hyperparameters

## Data Sources

- **ESPN API**: Historical game data (free)
- **The Odds API**: Real-time betting lines (free tier)
- **SportsDataIO**: Alternative data source (free trial)

## 🤝 Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Links

- **GitHub Repository**: [https://github.com/yourusername/cbb_predictor](https://github.com/yourusername/cbb_predictor)
- **Issues**: [https://github.com/yourusername/cbb_predictor/issues](https://github.com/yourusername/cbb_predictor/issues)

---

**Built with ❤️ for the basketball analytics community**

## Development Roadmap

### Phase 1 ✅ COMPLETE
- [x] Home court advantage
- [x] Margin of victory
- [x] Recency weighting
- [x] SOS adjustment
- [x] Comprehensive data collection (5,889 games)

### Phase 2 (Future)
- [ ] Pace adjustment (tempo-free stats)
- [ ] Pythagorean expectation
- [ ] Conference strength multipliers
- [ ] Four Factors (requires box score data)
- [ ] Advanced player tracking

### Target: 62-65% ATS accuracy (KenPom level)

## Contributing

This is a personal project for learning and experimentation with sports analytics.

## License

Private project - all rights reserved.

## Acknowledgments

- **KenPom**: Inspiration for rating methodology
- **Dean Oliver**: Four Factors framework
- **ESPN**: Free API access for historical data
- **The Odds API**: Real-time betting line data

---

**Last Updated**: January 12, 2026  
**Current Version**: Phase 1 Complete (v1.0)

