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

**Last Updated**: December 20, 2026 at 04:35 PM

![ATS Accuracy](https://img.shields.io/badge/ATS_Record-50.8%25-yellowgreen)

#### 🏆 Rolling ATS Performance

| Timeframe | ATS Record | Accuracy |
|-----------|------------|----------|
| **Latest** (2026-12-19) | 16-7 | **69.6%** |
| **Last 7 Days** | 35-18 | **66.0%** |
| **Last 30 Days** | 85-78 | **52.1%** |
| **All-Time** | 876-851 | **50.8%** |

**Over/Under Accuracy**: 52.2%

#### 🎯 Accuracy by Confidence (ATS)

| Confidence | Record | Accuracy |
|------------|--------|----------|
| **50%+** | 313-298 | **51.2%** |
| **60%+** | 157-137 | **53.4%** |
| **70%+** | 65-54 | **54.6%** |
| **80%+** | 27-21 | **56.2%** |

#### 🏀 ATS Accuracy by Conference

| Conference | Record | Accuracy |
|------------|--------|----------|
| Big South | 28-9 | **75.7%** |
| Mountain West | 50-30 | **62.5%** |
| United Athletic | 23-16 | **59.0%** |
| West Coast | 30-21 | **58.8%** |
| Patriot League | 17-12 | **58.6%** |
| Southern | 29-21 | **58.0%** |
| Missouri Valley | 34-26 | **56.7%** |
| Summit League | 18-14 | **56.2%** |
| Atlantic Coast | 63-51 | **55.3%** |
| Ohio Valley | 27-24 | **52.9%** |
| Atlantic 10 | 46-41 | **52.9%** |
| Southwestern Athletic | 28-25 | **52.8%** |
| Big 12 | 59-54 | **52.2%** |
| Mid-Eastern Athletic | 24-22 | **52.2%** |
| Southland | 27-25 | **51.9%** |
| Mid-American | 41-39 | **51.2%** |
| Big East | 36-35 | **50.7%** |
| America East | 19-19 | **50.0%** |
| Southeastern | 61-62 | **49.6%** |
| Sun Belt | 33-36 | **47.8%** |
| Conference USA | 27-30 | **47.4%** |
| Big West | 28-32 | **46.7%** |
| Metro | 27-32 | **45.8%** |
| Big Ten | 60-75 | **44.4%** |
| Atlantic Sun | 28-35 | **44.4%** |
| Horizon League | 20-25 | **44.4%** |
| Northeast | 15-20 | **42.9%** |
| Coastal Athletic Association | 26-35 | **42.6%** |
| Ivy League | 12-17 | **41.4%** |
| Big Sky | 22-35 | **38.6%** |
| American | 25-42 | **37.3%** |

> *A game counts for a conference if either team is a member.*

#### Combined Statistics

- **Total Predictions**: 1727
- **Overall Winner Accuracy**: 50.8%

#### 📅 Predictions for Today (2026-12-20)

| Matchup | Spread Pick | Total Pick | Confidence |
|---------|-------------|------------|------------|
| Fairleigh Dickinson Knights @ Nebraska Cornhuskers | **AWAY** (+33.5) | **UNDER** (148.5) | 94% |
| Marist Red Foxes @ Tennessee Volunteers | **AWAY** (+29.0) | **UNDER** (131.5) | 66% |
| Jackson St Tigers @ Saint Louis Billikens | **AWAY** (+30.5) | **OVER** (157.5) | 61% |
| Alcorn St Braves @ Minnesota Golden Gophers | **AWAY** (+36.0) | **UNDER** (150.0) | 93% |
| Gardner-Webb Bulldogs @ Georgia Bulldogs | **AWAY** (+29.0) | **OVER** (153.0) | 68% |
| New Haven Chargers @ Boston College Eagles | **AWAY** (+25.5) | **UNDER** (128.5) | 67% |
| Army Knights @ Rutgers Scarlet Knights | **AWAY** (+21.5) | **OVER** (150.5) | 69% |
| Niagara Purple Eagles @ Duquesne Dukes | **AWAY** (+17.0) | **UNDER** (141.5) | 64% |
| Portland St Vikings @ Oregon Ducks | **AWAY** (+13.5) | **UNDER** (156.0) | 95% |
| Central Connecticut St Blue Devils @ Fordham Rams | **AWAY** (+18.5) | **UNDER** (134.5) | 64% |
| Idaho State Bengals @ North Dakota St Bison | **HOME** (-7.5) | **UNDER** (154.5) | 80% |
| Southern Jaguars @ California Golden Bears | **AWAY** (+23.5) | **UNDER** (156.5) | 60% |
| San Diego Toreros @ Arizona St Sun Devils | **AWAY** (+13.5) | **OVER** (140.5) | 77% |
| Lehigh Mountain Hawks @ Florida Int'l Golden Panthers | **AWAY** (+11.5) | **UNDER** (156.0) | 54% |
| Illinois Fighting Illini @ Missouri Tigers | **HOME** (+19.5) | **UNDER** (170.5) | 93% |
| Northwestern Wildcats @ Oklahoma St Cowboys | **AWAY** (+15.0) | **OVER** (148.5) | 70% |
| Houston Cougars @ Florida St Seminoles | **HOME** (+12.5) | **UNDER** (148.5) | 66% |
| Florida Atlantic Owls @ Colorado St Rams | **HOME** (-5.0) | **UNDER** (157.0) | 87% |
| Utah Tech Trailblazers @ CSU Fullerton Titans | **AWAY** (+9.5) | **UNDER** (169.0) | 67% |
| Boston Univ. Terriers @ UMass Lowell River Hawks | **HOME** (+1.0) | **OVER** (140.0) | 70% |
| Manhattan Jaspers @ New Hampshire Wildcats | **HOME** (-1.5) | **OVER** (143.0) | 52% |
| Nevada Wolf Pack @ Loyola (Chi) Ramblers | **HOME** (+7.0) | **UNDER** (141.5) | 51% |
| UC Irvine Anteaters @ Hawai'i Rainbow Warriors | **HOME** (-1.0) | **UNDER** (142.0) | 35% |
| North Dakota Fighting Hawks @ Montana St Bobcats | **AWAY** (+10.0) | **UNDER** (150.0) | 41% |
| Kent State Golden Flashes @ Omaha Mavericks | **HOME** (+9.5) | **OVER** (144.0) | 49% |
| Sacred Heart Pioneers @ Dartmouth Big Green | **AWAY** (+3.5) | **UNDER** (155.0) | 29% |
| Delaware Blue Hens @ Bryant Bulldogs | **HOME** (+2.5) | **OVER** (136.5) | 38% |
| UConn Huskies @ Virginia Cavaliers | **HOME** (+3.5) | **UNDER** (142.5) | 50% |
| Northern Kentucky Norse @ Harvard Crimson | **AWAY** (+7.0) | **OVER** (139.0) | 24% |
| Bethune-Cookman Wildcats @ North Texas Mean Green | **AWAY** (+10.5) | **OVER** (143.0) | 13% |
| Siena Saints @ Colgate Raiders | **HOME** (+4.5) | **UNDER** (163.0) | 58% |
| Howard Bison @ UTEP Miners | **AWAY** (+7.5) | **UNDER** (141.0) | 21% |
| Vermont Catamounts @ Robert Morris Colonials | **HOME** (+0.0) | **UNDER** (134.0) | 22% |

> 📈 *ATS = Against The Spread (with Vegas lines). Updated daily via GitHub Actions.*

<!-- ACCURACY_STATS_END -->

<!-- RANKINGS_START -->

### 🏆 Top 25 Team Rankings

*Updated: December 20, 2026*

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

