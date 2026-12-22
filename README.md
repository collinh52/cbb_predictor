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

**Last Updated**: December 22, 2026 at 06:37 PM

![ATS Accuracy](https://img.shields.io/badge/ATS_Record-50.7%25-yellowgreen)

#### 🏆 Rolling ATS Performance

| Timeframe | ATS Record | Accuracy |
|-----------|------------|----------|
| **Latest** (2026-12-21) | 7-8 | **46.7%** |
| **Last 7 Days** | 39-28 | **58.2%** |
| **Last 30 Days** | 89-87 | **50.6%** |
| **All-Time** | 885-861 | **50.7%** |

**Over/Under Accuracy**: 52.1%

#### 🎯 Accuracy by Confidence (ATS)

| Confidence | Record | Accuracy |
|------------|--------|----------|
| **50%+** | 319-305 | **51.1%** |
| **60%+** | 162-143 | **53.1%** |
| **70%+** | 69-58 | **54.3%** |
| **80%+** | 28-22 | **56.0%** |

#### 🏀 ATS Accuracy by Conference

| Conference | Record | Accuracy |
|------------|--------|----------|
| Big South | 28-9 | **75.7%** |
| Mountain West | 50-30 | **62.5%** |
| United Athletic | 23-16 | **59.0%** |
| West Coast | 30-21 | **58.8%** |
| Patriot League | 17-12 | **58.6%** |
| Missouri Valley | 36-26 | **58.1%** |
| Southern | 29-22 | **56.9%** |
| Summit League | 18-14 | **56.2%** |
| Atlantic Coast | 64-51 | **55.7%** |
| Ohio Valley | 27-24 | **52.9%** |
| Atlantic 10 | 46-42 | **52.3%** |
| Mid-Eastern Athletic | 24-22 | **52.2%** |
| Southwestern Athletic | 28-26 | **51.9%** |
| Big 12 | 59-55 | **51.8%** |
| Big East | 37-35 | **51.4%** |
| Mid-American | 41-39 | **51.2%** |
| Southeastern | 62-62 | **50.0%** |
| America East | 19-19 | **50.0%** |
| Southland | 28-28 | **50.0%** |
| Sun Belt | 34-36 | **48.6%** |
| Conference USA | 27-30 | **47.4%** |
| Horizon League | 21-25 | **45.7%** |
| Big West | 28-34 | **45.2%** |
| Metro | 27-33 | **45.0%** |
| Atlantic Sun | 29-36 | **44.6%** |
| Northeast | 16-20 | **44.4%** |
| Big Ten | 61-77 | **44.2%** |
| Ivy League | 12-17 | **41.4%** |
| Coastal Athletic Association | 26-37 | **41.3%** |
| Big Sky | 22-35 | **38.6%** |
| American | 25-43 | **36.8%** |

> *A game counts for a conference if either team is a member.*

#### Combined Statistics

- **Total Predictions**: 1746
- **Overall Winner Accuracy**: 50.7%

#### 📅 Predictions for Today (2026-12-22)

| Matchup | Spread Pick | Total Pick | Confidence |
|---------|-------------|------------|------------|
| LIU Sharks @ San Diego St Aztecs | **HOME** (-27.5) | **UNDER** (144.0) | 65% |
| St. Thomas (MN) Tommies @ Stanford Cardinal | **HOME** (-11.5) | **UNDER** (143.5) | 56% |
| Fairleigh Dickinson Knights @ Indiana Hoosiers | **AWAY** (+35.5) | **UNDER** (149.0) | 85% |
| Lehigh Mountain Hawks @ Auburn Tigers | **AWAY** (+31.0) | **OVER** (149.0) | 58% |
| Marist Red Foxes @ Cincinnati Bearcats | **AWAY** (+29.5) | **UNDER** (132.0) | 71% |
| Harvard Crimson @ Saint Mary's Gaels | **AWAY** (+21.0) | **UNDER** (143.5) | 92% |
| Central Michigan Chippewas @ Arkansas Razorbacks | **AWAY** (+29.0) | **OVER** (155.0) | 78% |
| Fort Wayne Mastodons @ Wisconsin Badgers | **AWAY** (+26.0) | **OVER** (141.5) | 68% |
| La Salle Explorers @ BYU Cougars | **AWAY** (+27.5) | **UNDER** (159.5) | 65% |
| Morgan St Bears @ VCU Rams | **AWAY** (+34.5) | **OVER** (153.0) | 50% |
| Canisius Golden Griffins @ DePaul Blue Demons | **AWAY** (+34.0) | **UNDER** (137.0) | 86% |
| Chicago St Cougars @ Missouri Tigers | **AWAY** (+29.5) | **UNDER** (142.5) | 49% |
| Binghamton Bearcats @ Syracuse Orange | **AWAY** (+28.0) | **OVER** (142.5) | 72% |
| North Carolina Central Eagles @ South Carolina Gamecocks | **AWAY** (+27.0) | **OVER** (137.0) | 48% |
| Miss Valley St Delta Devils @ Ohio State Buckeyes | **AWAY** (+32.5) | **UNDER** (152.5) | 78% |
| Houston Christian Huskies @ TCU Horned Frogs | **AWAY** (+23.5) | **UNDER** (148.5) | 83% |
| UMBC Retrievers @ Grand Canyon Antelopes | **AWAY** (+28.5) | **UNDER** (151.5) | 81% |
| Western Michigan Broncos @ USC Trojans | **AWAY** (+22.0) | **OVER** (148.5) | 63% |
| Maryland-Eastern Shore Hawks @ Liberty Flames | **AWAY** (+26.0) | **OVER** (130.0) | 85% |
| Georgetown Hoyas @ UConn Huskies | **AWAY** (+13.5) | **UNDER** (151.5) | 95% |
| Stonehill Skyhawks @ Boston College Eagles | **AWAY** (+23.5) | **UNDER** (131.5) | 63% |
| UC Davis Aggies @ Seattle Redhawks | **AWAY** (+14.0) | **OVER** (140.5) | 52% |
| Arkansas-Little Rock Trojans @ Memphis Tigers | **AWAY** (+17.0) | **UNDER** (159.5) | 76% |
| Presbyterian Blue Hose @ Wake Forest Demon Deacons | **AWAY** (+18.5) | **OVER** (147.5) | 49% |
| Bethune-Cookman Wildcats @ Florida St Seminoles | **AWAY** (+21.5) | **UNDER** (158.0) | 51% |
| Alabama St Hornets @ Hawai'i Rainbow Warriors | **AWAY** (+21.5) | **OVER** (135.5) | 72% |
| Southern Utah Thunderbirds @ Utah Utes | **AWAY** (+16.5) | **OVER** (147.5) | 65% |
| Bryant Bulldogs @ George Mason Patriots | **AWAY** (+18.5) | **UNDER** (133.0) | 59% |
| UC San Diego Tritons @ San José St Spartans | **HOME** (-8.0) | **UNDER** (152.5) | 83% |
| Cal Poly Mustangs @ UNLV Rebels | **AWAY** (+11.0) | **OVER** (163.5) | 69% |
| Mercer Bears @ Tennessee Tech Golden Eagles | **AWAY** (+12.0) | **UNDER** (178.5) | 93% |
| Coppin St Eagles @ James Madison Dukes | **AWAY** (+20.5) | **OVER** (137.0) | 58% |
| Southern Illinois Salukis @ Drake Bulldogs | **HOME** (-4.0) | **UNDER** (144.5) | 74% |
| Eastern Washington Eagles @ Washington St Cougars | **HOME** (-5.0) | **OVER** (152.5) | 48% |
| Longwood Lancers @ Georgia Tech Yellow Jackets | **AWAY** (+10.5) | **UNDER** (165.0) | 69% |
| Wright St Raiders @ Miami (OH) RedHawks | **HOME** (-5.5) | **OVER** (158.5) | 47% |
| Elon Phoenix @ Radford Highlanders | **HOME** (+1.0) | **OVER** (143.5) | 67% |
| Jackson St Tigers @ Louisiana Tech Bulldogs | **AWAY** (+13.0) | **OVER** (132.5) | 69% |
| Saint Joseph's Hawks @ Penn State Nittany Lions | **HOME** (+1.0) | **UNDER** (148.0) | 51% |
| Creighton Bluejays @ Xavier Musketeers | **HOME** (-4.0) | **OVER** (159.0) | 36% |
| Boise State Broncos @ New Mexico Lobos | **HOME** (-2.5) | **UNDER** (164.5) | 67% |
| South Florida Bulls @ Charleston Cougars | **AWAY** (-1.5) | **UNDER** (173.0) | 74% |
| Samford Bulldogs @ Chattanooga Mocs | **AWAY** (+4.0) | **OVER** (150.0) | 47% |
| Temple Owls @ Princeton Tigers | **HOME** (-2.5) | **UNDER** (146.0) | 67% |
| Furman Paladins @ East Tennessee St Buccaneers | **HOME** (-2.0) | **UNDER** (145.0) | 46% |
| North Dakota St Bison @ CSU Northridge Matadors | **AWAY** (+7.5) | **UNDER** (167.0) | 60% |
| Texas Southern Tigers @ Rice Owls | **AWAY** (+13.0) | **UNDER** (154.5) | 40% |
| Norfolk St Spartans @ Drexel Dragons | **AWAY** (+7.0) | **OVER** (139.0) | 36% |
| UC Santa Barbara Gauchos @ Fresno St Bulldogs | **HOME** (+5.5) | **UNDER** (144.0) | 31% |
| Evansville Purple Aces @ Valparaiso Beacons | **AWAY** (+10.0) | **UNDER** (148.0) | 42% |
| Pacific Tigers @ Sacramento St Hornets | **HOME** (+2.5) | **OVER** (141.0) | 20% |
| Oklahoma Sooners @ SMU Mustangs | **AWAY** (+3.0) | **OVER** (145.5) | 46% |
| American Eagles @ Pennsylvania Quakers | **AWAY** (+5.0) | **UNDER** (150.5) | 51% |
| Marquette Golden Eagles @ Butler Bulldogs | **HOME** (+6.5) | **OVER** (143.5) | 17% |
| Santa Clara Broncos @ Oregon St Beavers | **AWAY** (+2.5) | **UNDER** (168.5) | 49% |

> 📈 *ATS = Against The Spread (with Vegas lines). Updated daily via GitHub Actions.*

<!-- ACCURACY_STATS_END -->

<!-- RANKINGS_START -->

### 🏆 Top 25 Team Rankings

*Updated: December 22, 2026*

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

