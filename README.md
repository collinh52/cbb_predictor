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

**Last Updated**: December 30, 2026 at 06:56 PM

![ATS Accuracy](https://img.shields.io/badge/ATS_Record-50.6%25-yellowgreen)

#### 🏆 Rolling ATS Performance

| Timeframe | ATS Record | Accuracy |
|-----------|------------|----------|
| **Latest** (2026-12-29) | 10-5 | **66.7%** |
| **Last 7 Days** | 10-7 | **58.8%** |
| **Last 30 Days** | 92-92 | **50.0%** |
| **All-Time** | 899-877 | **50.6%** |

**Over/Under Accuracy**: 52.3%

#### 🎯 Accuracy by Confidence (ATS)

| Confidence | Record | Accuracy |
|------------|--------|----------|
| **50%+** | 328-316 | **50.9%** |
| **60%+** | 167-151 | **52.5%** |
| **70%+** | 74-62 | **54.4%** |
| **80%+** | 31-23 | **57.4%** |

#### 🏀 ATS Accuracy by Conference

| Conference | Record | Accuracy |
|------------|--------|----------|
| Big South | 28-9 | **75.7%** |
| Mountain West | 50-31 | **61.7%** |
| West Coast | 31-21 | **59.6%** |
| Missouri Valley | 41-28 | **59.4%** |
| United Athletic | 23-16 | **59.0%** |
| Patriot League | 17-12 | **58.6%** |
| Summit League | 19-14 | **57.6%** |
| Mid-Eastern Athletic | 27-22 | **55.1%** |
| Southern | 29-24 | **54.7%** |
| Atlantic Coast | 64-53 | **54.7%** |
| Ohio Valley | 27-24 | **52.9%** |
| Atlantic 10 | 46-42 | **52.3%** |
| Big 12 | 60-55 | **52.2%** |
| Southwestern Athletic | 29-27 | **51.8%** |
| Mid-American | 41-39 | **51.2%** |
| Southland | 29-28 | **50.9%** |
| Southeastern | 64-62 | **50.8%** |
| Sun Belt | 35-36 | **49.3%** |
| Big East | 38-40 | **48.7%** |
| America East | 19-20 | **48.7%** |
| Conference USA | 27-31 | **46.6%** |
| Horizon League | 21-25 | **45.7%** |
| Metro | 28-34 | **45.2%** |
| Big West | 28-34 | **45.2%** |
| Big Ten | 62-77 | **44.6%** |
| Northeast | 16-20 | **44.4%** |
| Atlantic Sun | 29-37 | **43.9%** |
| Coastal Athletic Association | 26-37 | **41.3%** |
| Ivy League | 12-18 | **40.0%** |
| Big Sky | 22-35 | **38.6%** |
| American | 25-44 | **36.2%** |

> *A game counts for a conference if either team is a member.*

#### Combined Statistics

- **Total Predictions**: 1776
- **Overall Winner Accuracy**: 50.6%

#### 📅 Predictions for Today (2026-12-30)

| Matchup | Spread Pick | Total Pick | Confidence |
|---------|-------------|------------|------------|
| New Haven Chargers @ Nebraska Cornhuskers | **AWAY** (+37.5) | **UNDER** (140.0) | 91% |
| IUPUI Jaguars @ Northern Kentucky Norse | **HOME** (-2.5) | **UNDER** (160.5) | 77% |
| Toledo Rockets @ Michigan Wolverines | **AWAY** (+23.0) | **UNDER** (163.0) | 84% |
| Duke Blue Devils @ Georgia Tech Yellow Jackets | **HOME** (+20.5) | **UNDER** (155.5) | 82% |
| East Carolina Pirates @ Memphis Tigers | **AWAY** (+16.5) | **UNDER** (157.0) | 48% |
| Colorado St Rams @ Wisconsin Badgers | **AWAY** (+10.5) | **OVER** (148.0) | 53% |
| Richmond Spiders @ George Mason Patriots | **AWAY** (+9.0) | **UNDER** (143.0) | 81% |
| La Salle Explorers @ Dayton Flyers | **AWAY** (+11.0) | **UNDER** (144.0) | 78% |
| Morehead St Eagles @ Tenn-Martin Skyhawks | **AWAY** (+9.5) | **UNDER** (142.5) | 88% |
| Lafayette Leopards @ Navy Midshipmen | **HOME** (+1.0) | **OVER** (134.0) | 51% |
| Chattanooga Mocs @ Western Carolina Catamounts | **HOME** (-4.0) | **OVER** (150.0) | 56% |
| Saint Louis Billikens @ Fordham Rams | **AWAY** (-5.0) | **UNDER** (153.0) | 80% |
| Rhode Island Rams @ Saint Joseph's Hawks | **HOME** (-6.0) | **UNDER** (141.0) | 75% |
| Lindenwood Lions @ SIU-Edwardsville Cougars | **HOME** (-5.5) | **UNDER** (138.5) | 54% |
| The Citadel Bulldogs @ UNC Greensboro Spartans | **AWAY** (+7.0) | **OVER** (142.0) | 72% |
| Akron Zips @ Massachusetts Minutemen | **AWAY** (-3.5) | **OVER** (155.0) | 45% |
| Tennessee Tech Golden Eagles @ Wofford Terriers | **HOME** (+11.0) | **UNDER** (173.5) | 78% |
| Stetson Hatters @ Arkansas-Little Rock Trojans | **AWAY** (+8.5) | **UNDER** (157.0) | 57% |
| South Florida Bulls @ Tulsa Golden Hurricane | **AWAY** (+4.0) | **OVER** (157.5) | 37% |
| Army Knights @ Holy Cross Crusaders | **AWAY** (-2.0) | **OVER** (142.0) | 58% |
| Green Bay Phoenix @ Oakland Golden Grizzlies | **AWAY** (+3.0) | **OVER** (150.0) | 33% |
| Northern Illinois Huskies @ Youngstown St Penguins | **AWAY** (-2.0) | **UNDER** (146.5) | 57% |
| VCU Rams @ St. Bonaventure Bonnies | **HOME** (+5.5) | **OVER** (146.5) | 39% |
| Boston Univ. Terriers @ Loyola (MD) Greyhounds | **HOME** (+10.0) | **OVER** (140.0) | 53% |
| Robert Morris Colonials @ Fort Wayne Mastodons | **HOME** (-1.5) | **UNDER** (137.5) | 36% |
| Louisville Cardinals @ Virginia Tech Hokies | **AWAY** (-1.5) | **OVER** (147.5) | 30% |
| Wright St Raiders @ Cleveland St Vikings | **HOME** (+11.5) | **OVER** (149.5) | 55% |
| East Tennessee St Buccaneers @ Mercer Bears | **HOME** (+0.0) | **UNDER** (154.5) | 35% |
| Temple Owls @ Rice Owls | **HOME** (+1.0) | **UNDER** (152.0) | 50% |
| Davidson Wildcats @ Duquesne Dukes | **HOME** (+3.5) | **UNDER** (136.5) | 16% |
| American Eagles @ Lehigh Mountain Hawks | **HOME** (+2.0) | **UNDER** (143.0) | 18% |
| Furman Paladins @ VMI Keydets | **HOME** (+6.5) | **UNDER** (154.0) | 48% |
| Milwaukee Panthers @ Detroit Mercy Titans | **HOME** (+2.5) | **UNDER** (153.5) | 33% |
| GW Revolutionaries @ Loyola (Chi) Ramblers | **HOME** (+4.0) | **OVER** (141.5) | 18% |
| Tulane Green Wave @ UAB Blazers | **AWAY** (+4.5) | **UNDER** (149.0) | 18% |
| Colgate Raiders @ Bucknell Bison | **HOME** (+3.0) | **OVER** (138.0) | 35% |
| Xavier Musketeers @ Georgetown Hoyas | **HOME** (+2.5) | **UNDER** (162.5) | 28% |

> 📈 *ATS = Against The Spread (with Vegas lines). Updated daily via GitHub Actions.*

<!-- ACCURACY_STATS_END -->

<!-- RANKINGS_START -->

### 🏆 Top 25 Team Rankings

*Updated: December 30, 2026*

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

