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

**Last Updated**: December 18, 2026 at 05:08 PM

![ATS Accuracy](https://img.shields.io/badge/ATS_Record-50.5%25-yellowgreen)

#### 🏆 Rolling ATS Performance

| Timeframe | ATS Record | Accuracy |
|-----------|------------|----------|
| **Latest** (2026-12-17) | 0-2 | **0.0%** |
| **Last 7 Days** | 20-19 | **51.3%** |
| **Last 30 Days** | 75-72 | **51.0%** |
| **All-Time** | 858-842 | **50.5%** |

**Over/Under Accuracy**: 51.9%

#### 🎯 Accuracy by Confidence (ATS)

| Confidence | Record | Accuracy |
|------------|--------|----------|
| **50%+** | 301-292 | **50.8%** |
| **60%+** | 149-133 | **52.8%** |
| **70%+** | 59-54 | **52.2%** |
| **80%+** | 23-21 | **52.3%** |

#### 🏀 ATS Accuracy by Conference

| Conference | Record | Accuracy |
|------------|--------|----------|
| Big South | 28-9 | **75.7%** |
| Mountain West | 49-30 | **62.0%** |
| United Athletic | 23-16 | **59.0%** |
| West Coast | 30-21 | **58.8%** |
| Southern | 27-19 | **58.7%** |
| Patriot League | 17-12 | **58.6%** |
| Summit League | 18-14 | **56.2%** |
| Missouri Valley | 32-25 | **56.1%** |
| Atlantic Coast | 62-50 | **55.4%** |
| Ohio Valley | 27-24 | **52.9%** |
| Big 12 | 58-54 | **51.8%** |
| Atlantic 10 | 44-41 | **51.8%** |
| Mid-American | 40-38 | **51.3%** |
| Mid-Eastern Athletic | 23-22 | **51.1%** |
| Southland | 24-23 | **51.1%** |
| Southwestern Athletic | 26-25 | **51.0%** |
| America East | 19-19 | **50.0%** |
| Southeastern | 61-62 | **49.6%** |
| Big East | 33-34 | **49.3%** |
| Conference USA | 27-30 | **47.4%** |
| Big West | 28-32 | **46.7%** |
| Metro | 27-32 | **45.8%** |
| Sun Belt | 30-36 | **45.5%** |
| Big Ten | 60-75 | **44.4%** |
| Horizon League | 20-25 | **44.4%** |
| Atlantic Sun | 27-34 | **44.3%** |
| Northeast | 15-20 | **42.9%** |
| Coastal Athletic Association | 25-35 | **41.7%** |
| Ivy League | 12-17 | **41.4%** |
| Big Sky | 22-35 | **38.6%** |
| American | 25-42 | **37.3%** |

> *A game counts for a conference if either team is a member.*

#### Combined Statistics

- **Total Predictions**: 1700
- **Overall Winner Accuracy**: 50.5%

#### 📅 Predictions for Today (2026-12-18)

| Matchup | Spread Pick | Total Pick | Confidence |
|---------|-------------|------------|------------|
| Southern Indiana Screaming Eagles @ Vanderbilt Commodores | **AWAY** (+39.5) | **UNDER** (150.0) | 67% |
| Iowa State Cyclones @ Missouri St Bears | **HOME** (+30.0) | **OVER** (133.0) | 69% |
| Iona Gaels @ Saint Mary's Gaels | **AWAY** (+21.5) | **UNDER** (143.5) | 71% |
| Georgia St Panthers @ Pittsburgh Panthers | **AWAY** (+20.0) | **UNDER** (147.5) | 72% |
| Grand Canyon Antelopes @ Florida Gators | **HOME** (-11.5) | **UNDER** (149.5) | 56% |
| South Carolina St Bulldogs @ Wichita St Shockers | **AWAY** (+25.5) | **UNDER** (146.5) | 85% |
| Arkansas-Little Rock Trojans @ Kansas St Wildcats | **AWAY** (+13.5) | **UNDER** (156.5) | 53% |
| Weber State Wildcats @ UC Santa Barbara Gauchos | **AWAY** (+19.5) | **UNDER** (149.5) | 49% |
| Southern Jaguars @ Pacific Tigers | **AWAY** (+14.5) | **UNDER** (144.0) | 57% |
| Alabama St Hornets @ Air Force Falcons | **AWAY** (+10.0) | **UNDER** (157.0) | 91% |
| Missouri Tigers @ Indiana Hoosiers | **HOME** (-8.5) | **UNDER** (149.5) | 62% |
| New Haven Chargers @ Stony Brook Seawolves | **AWAY** (+15.5) | **OVER** (127.0) | 59% |
| Arkansas Razorbacks @ Arizona Wildcats | **AWAY** (+8.5) | **OVER** (159.5) | 66% |
| N Colorado Bears @ Charleston Cougars | **AWAY** (+12.5) | **UNDER** (164.0) | 84% |
| Colorado St Rams @ Nevada Wolf Pack | **HOME** (-4.5) | **UNDER** (150.5) | 76% |
| Utah Tech Trailblazers @ UC Riverside Highlanders | **AWAY** (+4.5) | **OVER** (154.0) | 36% |
| Drake Bulldogs @ Davidson Wildcats | **HOME** (-4.0) | **OVER** (137.5) | 34% |
| Le Moyne Dolphins @ Saint Peter's Peacocks | **AWAY** (+5.5) | **OVER** (132.5) | 58% |
| William & Mary Tribe @ Richmond Spiders | **AWAY** (+5.5) | **UNDER** (163.5) | 55% |
| South Carolina Gamecocks @ Maryland Terrapins | **HOME** (-3.5) | **UNDER** (142.5) | 54% |
| San José St Spartans @ Stanford Cardinal | **AWAY** (+11.5) | **OVER** (143.5) | 48% |
| SIU-Edwardsville Cougars @ Valparaiso Beacons | **AWAY** (+12.5) | **UNDER** (140.0) | 54% |
| Miss Valley St Delta Devils @ Tulane Green Wave | **AWAY** (+13.5) | **UNDER** (146.5) | 38% |
| Fairleigh Dickinson Knights @ Loyola (MD) Greyhounds | **HOME** (+1.5) | **OVER** (140.5) | 23% |
| High Point Panthers @ LSU Tigers | **AWAY** (+7.5) | **OVER** (154.5) | 33% |
| Loyola (Chi) Ramblers @ Florida Atlantic Owls | **HOME** (+2.5) | **UNDER** (149.5) | 45% |
| Northern Iowa Panthers @ Southern Illinois Salukis | **AWAY** (+7.5) | **UNDER** (155.0) | 60% |
| New Mexico Lobos @ UC Irvine Anteaters | **HOME** (+5.0) | **UNDER** (150.0) | 29% |
| Pepperdine Waves @ Montana Grizzlies | **HOME** (+3.0) | **OVER** (139.0) | 52% |
| Binghamton Bearcats @ Niagara Purple Eagles | **AWAY** (+3.0) | **UNDER** (140.5) | 10% |
| Kentucky Wildcats @ North Carolina Tar Heels | **HOME** (+1.5) | **UNDER** (152.5) | 13% |
| Gonzaga Bulldogs @ Michigan St Spartans | **AWAY** (+2.5) | **UNDER** (150.5) | 30% |
| Campbell Fighting Camels @ East Carolina Pirates | **HOME** (+1.5) | **OVER** (149.5) | 30% |
| South Dakota St Jackrabbits @ Eastern Kentucky Colonels | **HOME** (+3.0) | **OVER** (150.5) | 13% |
| Belmont Bruins @ Bradley Braves | **HOME** (+2.0) | **OVER** (131.0) | 48% |

> 📈 *ATS = Against The Spread (with Vegas lines). Updated daily via GitHub Actions.*

<!-- ACCURACY_STATS_END -->

<!-- RANKINGS_START -->

### 🏆 Top 25 Team Rankings

*Updated: December 18, 2026*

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

