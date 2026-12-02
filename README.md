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

**Last Updated**: December 02, 2026 at 09:48 AM

![ATS Accuracy](https://img.shields.io/badge/ATS_Record-50.7%25-yellowgreen)

#### 🏆 Rolling ATS Performance

| Timeframe | ATS Record | Accuracy |
|-----------|------------|----------|
| **Latest** (2026-11-30) | 1-0 | **100.0%** |
| **Last 7 Days** | 9-9 | **50.0%** |
| **Last 30 Days** | 44-35 | **55.7%** |
| **All-Time** | 808-785 | **50.7%** |

**Over/Under Accuracy**: 51.2%

#### 🎯 Accuracy by Confidence (ATS)

| Confidence | Record | Accuracy |
|------------|--------|----------|
| **50%+** | 270-262 | **50.8%** |
| **60%+** | 128-112 | **53.3%** |
| **70%+** | 45-41 | **52.3%** |
| **80%+** | 15-14 | **51.7%** |

#### 🏀 ATS Accuracy by Conference

| Conference | Record | Accuracy |
|------------|--------|----------|
| Big South | 28-8 | **77.8%** |
| Mountain West | 45-27 | **62.5%** |
| United Athletic | 22-14 | **61.1%** |
| Southern | 25-17 | **59.5%** |
| Patriot League | 17-12 | **58.6%** |
| West Coast | 28-20 | **58.3%** |
| Summit League | 17-13 | **56.7%** |
| Mid-Eastern Athletic | 22-17 | **56.4%** |
| Atlantic Coast | 59-47 | **55.7%** |
| Missouri Valley | 28-23 | **54.9%** |
| Ohio Valley | 25-22 | **53.2%** |
| Atlantic 10 | 42-38 | **52.5%** |
| Southwestern Athletic | 26-24 | **52.0%** |
| Big 12 | 56-52 | **51.9%** |
| Big East | 33-32 | **50.8%** |
| Mid-American | 31-31 | **50.0%** |
| America East | 19-19 | **50.0%** |
| Conference USA | 27-28 | **49.1%** |
| Big West | 25-26 | **49.0%** |
| Southland | 20-21 | **48.8%** |
| Southeastern | 59-62 | **48.8%** |
| Metro | 24-26 | **48.0%** |
| Northeast | 14-17 | **45.2%** |
| Sun Belt | 26-32 | **44.8%** |
| Big Ten | 55-68 | **44.7%** |
| Atlantic Sun | 25-31 | **44.6%** |
| Horizon League | 17-23 | **42.5%** |
| Coastal Athletic Association | 24-33 | **42.1%** |
| Big Sky | 20-30 | **40.0%** |
| Ivy League | 10-16 | **38.5%** |
| American | 25-42 | **37.3%** |

> *A game counts for a conference if either team is a member.*

#### Combined Statistics

- **Total Predictions**: 1593
- **Overall Winner Accuracy**: 50.7%

#### 📅 Predictions for Today (2026-12-02)

| Matchup | Spread Pick | Total Pick | Confidence |
|---------|-------------|------------|------------|
| West Florida Argonauts @ South Florida Bulls | **HOME** (-19.0) | **UNDER** (155.5) | 70% |
| Arkansas-Pine Bluff Golden Lions @ Saint Louis Billikens | **AWAY** (+42.5) | **UNDER** (163.5) | 68% |
| Miss Valley St Delta Devils @ Michigan Wolverines | **AWAY** (+42.0) | **UNDER** (160.5) | 91% |
| Central Arkansas Bears @ Houston Cougars | **AWAY** (+33.0) | **UNDER** (141.5) | 52% |
| Cornell Big Red @ LIU Sharks | **AWAY** (-2.5) | **OVER** (158.5) | 57% |
| Monmouth Hawks @ Cincinnati Bearcats | **AWAY** (+25.0) | **UNDER** (147.5) | 85% |
| Robert Morris Colonials @ IUPUI Jaguars | **AWAY** (+3.5) | **UNDER** (149.0) | 84% |
| Stonehill Skyhawks @ Providence Friars | **AWAY** (+33.0) | **OVER** (145.5) | 64% |
| Texas Southern Tigers @ Xavier Musketeers | **AWAY** (+36.5) | **OVER** (160.0) | 63% |
| American Eagles @ Maryland Terrapins | **AWAY** (+19.0) | **UNDER** (143.0) | 83% |
| Loyola (MD) Greyhounds @ Dayton Flyers | **AWAY** (+23.5) | **OVER** (138.5) | 53% |
| Chicago St Cougars @ Murray St Racers | **AWAY** (+26.5) | **OVER** (150.0) | 65% |
| SE Louisiana Lions @ GW Revolutionaries | **AWAY** (+19.5) | **UNDER** (145.0) | 48% |
| Georgia Tech Yellow Jackets @ Mississippi St Bulldogs | **AWAY** (+13.5) | **UNDER** (160.5) | 61% |
| Stanford Cardinal @ Texas A&M Aggies | **HOME** (-11.5) | **UNDER** (155.5) | 57% |
| George Mason Patriots @ High Point Panthers | **HOME** (-4.0) | **UNDER** (145.5) | 71% |
| Ball State Cardinals @ Akron Zips | **AWAY** (+13.0) | **OVER** (137.0) | 58% |
| Fresno St Bulldogs @ Santa Clara Broncos | **AWAY** (+12.0) | **UNDER** (160.5) | 76% |
| Jackson St Tigers @ Memphis Tigers | **AWAY** (+27.5) | **UNDER** (160.0) | 49% |
| Dartmouth Big Green @ Davidson Wildcats | **AWAY** (+14.5) | **UNDER** (140.5) | 52% |
| Presbyterian Blue Hose @ Butler Bulldogs | **AWAY** (+19.5) | **UNDER** (153.5) | 69% |
| Coastal Carolina Chanticleers @ Queens University Royals | **HOME** (-4.0) | **UNDER** (159.0) | 54% |
| Washington Huskies @ USC Trojans | **AWAY** (+14.5) | **UNDER** (152.5) | 56% |
| Kentucky Wildcats @ Virginia Cavaliers | **AWAY** (+13.5) | **UNDER** (153.5) | 80% |
| Holy Cross Crusaders @ Northeastern Huskies | **AWAY** (+15.0) | **UNDER** (153.0) | 51% |
| Maryland-Eastern Shore Hawks @ Stony Brook Seawolves | **AWAY** (+19.0) | **OVER** (130.5) | 78% |
| Valparaiso Beacons @ UIC Flames | **HOME** (-4.0) | **OVER** (141.0) | 46% |
| Pacific Tigers @ Nevada Wolf Pack | **AWAY** (+11.5) | **UNDER** (141.0) | 71% |
| Detroit Mercy Titans @ Fort Wayne Mastodons | **AWAY** (+12.0) | **UNDER** (154.5) | 86% |
| UL Monroe Warhawks @ Lamar Cardinals | **AWAY** (+15.5) | **UNDER** (162.0) | 92% |
| Austin Peay Governors @ Wyoming Cowboys | **AWAY** (+13.5) | **UNDER** (148.0) | 49% |
| Central Michigan Chippewas @ Miami (OH) RedHawks | **AWAY** (+13.0) | **OVER** (155.0) | 58% |
| Minnesota Golden Gophers @ Michigan St Spartans | **AWAY** (+8.5) | **UNDER** (138.5) | 53% |
| Buffalo Bulls @ Western Michigan Broncos | **AWAY** (+7.5) | **OVER** (147.5) | 54% |
| UMass Lowell River Hawks @ Georgetown Hoyas | **AWAY** (+19.0) | **UNDER** (148.0) | 57% |
| UNC Asheville Bulldogs @ Lipscomb Bisons | **AWAY** (+7.5) | **UNDER** (158.0) | 86% |
| Ohio State Buckeyes @ Nebraska Cornhuskers | **AWAY** (+7.5) | **UNDER** (151.5) | 82% |
| Illinois St Redbirds @ Eastern Illinois Panthers | **HOME** (+18.0) | **UNDER** (140.5) | 57% |
| Charleston Cougars @ Charlotte 49ers | **HOME** (-4.5) | **UNDER** (155.0) | 73% |
| Boston Univ. Terriers @ Fordham Rams | **AWAY** (+8.5) | **UNDER** (144.5) | 73% |
| Vanderbilt Commodores @ Notre Dame Fighting Irish | **HOME** (+6.5) | **OVER** (152.5) | 51% |
| Alabama Crimson Tide @ Miami Hurricanes | **AWAY** (+6.5) | **UNDER** (169.5) | 45% |
| Northern Kentucky Norse @ Oakland Golden Grizzlies | **AWAY** (+7.0) | **OVER** (150.0) | 74% |
| Florida Atlantic Owls @ Florida Int'l Golden Panthers | **HOME** (-2.0) | **UNDER** (164.5) | 70% |
| Massachusetts Minutemen @ Eastern Michigan Eagles | **HOME** (-2.5) | **OVER** (135.0) | 69% |
| Louisiana Tech Bulldogs @ Texas State Bobcats | **AWAY** (+11.0) | **UNDER** (139.5) | 49% |
| Harvard Crimson @ New Hampshire Wildcats | **HOME** (+4.0) | **OVER** (132.0) | 37% |
| Grand Canyon Antelopes @ Oklahoma St Cowboys | **AWAY** (+5.5) | **UNDER** (165.0) | 50% |
| Youngstown St Penguins @ Cleveland St Vikings | **HOME** (-2.0) | **OVER** (146.0) | 60% |
| Bucknell Bison @ Delaware Blue Hens | **AWAY** (+6.5) | **OVER** (140.0) | 37% |
| Saint Peter's Peacocks @ Manhattan Jaspers | **AWAY** (+4.5) | **OVER** (127.5) | 68% |
| Bowling Green Falcons @ Kent State Golden Flashes | **HOME** (-3.5) | **OVER** (145.5) | 51% |
| California Golden Bears @ Utah Utes | **HOME** (-1.0) | **OVER** (142.0) | 35% |
| Campbell Fighting Camels @ Longwood Lancers | **HOME** (+1.0) | **OVER** (153.5) | 36% |
| UNLV Rebels @ San Francisco Dons | **HOME** (-1.5) | **OVER** (151.5) | 35% |
| Toledo Rockets @ Ohio Bobcats | **AWAY** (+3.0) | **UNDER** (160.0) | 34% |
| Navy Midshipmen @ NJIT Highlanders | **HOME** (+1.5) | **OVER** (131.0) | 25% |
| The Citadel Bulldogs @ Charleston Southern Buccaneers | **AWAY** (+3.0) | **OVER** (146.0) | 52% |
| Houston Christian Huskies @ Louisiana Ragin' Cajuns | **AWAY** (+2.0) | **UNDER** (131.5) | 16% |
| Winthrop Eagles @ South Carolina St Bulldogs | **HOME** (+1.0) | **UNDER** (160.5) | 59% |
| Tenn-Martin Skyhawks @ Eastern Kentucky Colonels | **HOME** (+3.5) | **UNDER** (147.5) | 43% |
| Samford Bulldogs @ UAB Blazers | **AWAY** (+6.0) | **UNDER** (158.5) | 32% |
| SIU-Edwardsville Cougars @ Indiana St Sycamores | **AWAY** (+4.5) | **UNDER** (138.0) | 26% |
| Tulane Green Wave @ Southern Miss Golden Eagles | **AWAY** (+3.0) | **UNDER** (151.5) | 24% |
| Bellarmine Knights @ Morehead St Eagles | **HOME** (+1.0) | **OVER** (143.0) | 44% |
| UNC Wilmington Seahawks @ Marshall Thundering Herd | **HOME** (+4.0) | **UNDER** (156.0) | 17% |
| UMBC Retrievers @ Army Knights | **AWAY** (+2.5) | **OVER** (144.0) | 34% |
| Georgia Southern Eagles @ South Carolina Upstate Spartans | **HOME** (+5.0) | **UNDER** (154.0) | 29% |

> 📈 *ATS = Against The Spread (with Vegas lines). Updated daily via GitHub Actions.*

<!-- ACCURACY_STATS_END -->

<!-- RANKINGS_START -->

### 🏆 Top 25 Team Rankings

*Updated: December 02, 2026*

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

