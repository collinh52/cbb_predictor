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

**Last Updated**: December 05, 2026 at 07:44 PM

![ATS Accuracy](https://img.shields.io/badge/ATS_Record-50.7%25-yellowgreen)

#### 🏆 Rolling ATS Performance

| Timeframe | ATS Record | Accuracy |
|-----------|------------|----------|
| **Latest** (2026-12-04) | 2-4 | **33.3%** |
| **Last 7 Days** | 19-20 | **48.7%** |
| **Last 30 Days** | 57-46 | **55.3%** |
| **All-Time** | 824-802 | **50.7%** |

**Over/Under Accuracy**: 51.7%

#### 🎯 Accuracy by Confidence (ATS)

| Confidence | Record | Accuracy |
|------------|--------|----------|
| **50%+** | 282-269 | **51.2%** |
| **60%+** | 136-117 | **53.8%** |
| **70%+** | 50-42 | **54.3%** |
| **80%+** | 16-14 | **53.3%** |

#### 🏀 ATS Accuracy by Conference

| Conference | Record | Accuracy |
|------------|--------|----------|
| Big South | 28-8 | **77.8%** |
| Mountain West | 46-28 | **62.2%** |
| United Athletic | 22-14 | **61.1%** |
| West Coast | 29-20 | **59.2%** |
| Patriot League | 17-12 | **58.6%** |
| Southern | 25-18 | **58.1%** |
| Summit League | 17-13 | **56.7%** |
| Atlantic Coast | 59-47 | **55.7%** |
| Mid-Eastern Athletic | 22-18 | **55.0%** |
| Missouri Valley | 28-24 | **53.8%** |
| Ohio Valley | 25-22 | **53.2%** |
| Atlantic 10 | 43-39 | **52.4%** |
| Southwestern Athletic | 26-24 | **52.0%** |
| Mid-American | 35-33 | **51.5%** |
| Big 12 | 56-53 | **51.4%** |
| Big East | 33-32 | **50.8%** |
| America East | 19-19 | **50.0%** |
| Conference USA | 27-28 | **49.1%** |
| Southland | 20-21 | **48.8%** |
| Southeastern | 59-62 | **48.8%** |
| Metro | 27-29 | **48.2%** |
| Big West | 26-28 | **48.1%** |
| Big Ten | 58-68 | **46.0%** |
| Sun Belt | 26-32 | **44.8%** |
| Atlantic Sun | 25-32 | **43.9%** |
| Horizon League | 19-25 | **43.2%** |
| Northeast | 14-19 | **42.4%** |
| Coastal Athletic Association | 24-33 | **42.1%** |
| Big Sky | 21-32 | **39.6%** |
| Ivy League | 11-17 | **39.3%** |
| American | 25-42 | **37.3%** |

> *A game counts for a conference if either team is a member.*

#### Combined Statistics

- **Total Predictions**: 1626
- **Overall Winner Accuracy**: 50.7%

#### 📅 Predictions for Today (2026-12-05)

| Matchup | Spread Pick | Total Pick | Confidence |
|---------|-------------|------------|------------|
| UMKC Kangaroos @ Duquesne Dukes | **HOME** (-10.0) | **OVER** (139.5) | 56% |
| Seattle Redhawks @ San José St Spartans | **HOME** (+2.5) | **OVER** (144.5) | 63% |
| Texas State Bobcats @ Houston Cougars | **AWAY** (+23.5) | **UNDER** (136.0) | 57% |
| Texas A&M-CC Islanders @ Nicholls St Colonels | **AWAY** (-1.5) | **UNDER** (138.5) | 54% |
| SE Missouri St Redhawks @ Saint Louis Billikens | **AWAY** (+25.5) | **UNDER** (161.5) | 89% |
| Montana Grizzlies @ Utah State Aggies | **AWAY** (+25.0) | **UNDER** (149.5) | 55% |
| Stetson Hatters @ Miami Hurricanes | **AWAY** (+35.5) | **UNDER** (153.5) | 58% |
| Eastern Kentucky Colonels @ Auburn Tigers | **AWAY** (+29.5) | **OVER** (151.5) | 76% |
| Oral Roberts Golden Eagles @ Arkansas Razorbacks | **AWAY** (+22.0) | **OVER** (153.0) | 80% |
| Tarleton State Texans @ Pittsburgh Panthers | **AWAY** (+23.0) | **UNDER** (147.5) | 86% |
| Southern Miss Golden Eagles @ Oregon St Beavers | **AWAY** (+17.0) | **UNDER** (158.0) | 88% |
| Hampton Pirates @ Howard Bison | **HOME** (-7.5) | **OVER** (136.0) | 66% |
| Tenn-Martin Skyhawks @ South Carolina Gamecocks | **AWAY** (+14.0) | **UNDER** (137.5) | 90% |
| Northwestern Wildcats @ BYU Cougars | **AWAY** (+14.5) | **UNDER** (149.5) | 51% |
| Houston Christian Huskies @ McNeese Cowboys | **HOME** (-10.0) | **UNDER** (142.5) | 76% |
| Purdue Boilermakers @ Iowa State Cyclones | **HOME** (-6.5) | **OVER** (141.5) | 48% |
| Milwaukee Panthers @ Northern Illinois Huskies | **HOME** (-4.5) | **UNDER** (143.5) | 70% |
| South Dakota Coyotes @ San Francisco Dons | **HOME** (-8.5) | **OVER** (143.5) | 68% |
| Virginia Tech Hokies @ West Virginia Mountaineers | **HOME** (-8.0) | **UNDER** (142.5) | 84% |
| Tennessee St Tigers @ Florida A&M Rattlers | **HOME** (+19.0) | **UNDER** (151.0) | 58% |
| Northwestern St Demons @ Lamar Cardinals | **AWAY** (+13.5) | **UNDER** (150.5) | 93% |
| Long Beach St 49ers @ CSU Fullerton Titans | **HOME** (-8.0) | **OVER** (156.5) | 51% |
| Sacramento St Hornets @ Utah Valley Wolverines | **HOME** (-8.0) | **OVER** (154.5) | 46% |
| North Alabama Lions @ Charlotte 49ers | **AWAY** (+16.5) | **UNDER** (144.0) | 63% |
| UC San Diego Tritons @ UC Irvine Anteaters | **HOME** (-7.0) | **UNDER** (152.5) | 91% |
| East Texas A&M Lions @ Stephen F. Austin Lumberjacks | **AWAY** (+12.5) | **UNDER** (142.5) | 84% |
| Xavier Musketeers @ Cincinnati Bearcats | **HOME** (-3.5) | **UNDER** (153.0) | 47% |
| Middle Tennessee Blue Raiders @ Belmont Bruins | **HOME** (-6.0) | **OVER** (141.5) | 87% |
| Arkansas-Little Rock Trojans @ Arkansas St Red Wolves | **AWAY** (+10.5) | **UNDER** (170.0) | 82% |
| Butler Bulldogs @ North Carolina Tar Heels | **HOME** (-6.0) | **UNDER** (157.0) | 59% |
| UNLV Rebels @ San Diego St Aztecs | **AWAY** (+9.0) | **UNDER** (156.5) | 65% |
| Valparaiso Beacons @ UNC Wilmington Seahawks | **HOME** (-5.5) | **UNDER** (154.5) | 83% |
| Samford Bulldogs @ Tennessee Tech Golden Eagles | **AWAY** (+8.0) | **UNDER** (171.0) | 86% |
| Colorado St Rams @ Colorado Buffaloes | **HOME** (-4.0) | **UNDER** (150.5) | 52% |
| San Diego Toreros @ Wyoming Cowboys | **AWAY** (+8.5) | **OVER** (145.0) | 48% |
| Kennesaw St Owls @ Austin Peay Governors | **HOME** (-1.5) | **UNDER** (156.5) | 39% |
| Wofford Terriers @ Mercer Bears | **HOME** (-4.5) | **UNDER** (165.0) | 55% |
| Cal Poly Mustangs @ UC Santa Barbara Gauchos | **AWAY** (+11.0) | **OVER** (158.5) | 36% |
| UMass Lowell River Hawks @ Boston College Eagles | **AWAY** (+16.5) | **OVER** (136.0) | 49% |
| Southern Indiana Screaming Eagles @ Indiana St Sycamores | **AWAY** (+10.5) | **UNDER** (143.0) | 52% |
| Louisiana Ragin' Cajuns @ Tulane Green Wave | **AWAY** (+5.5) | **OVER** (134.5) | 47% |
| Maryland Terrapins @ Ohio State Buckeyes | **AWAY** (+7.5) | **UNDER** (155.0) | 76% |
| Cal Baptist Lancers @ UC Riverside Highlanders | **AWAY** (+7.5) | **UNDER** (144.5) | 50% |
| Wake Forest Demon Deacons @ Massachusetts Minutemen | **HOME** (+9.5) | **OVER** (146.0) | 70% |
| Weber State Wildcats @ Southern Utah Thunderbirds | **HOME** (-3.5) | **OVER** (160.5) | 39% |
| North Dakota St Bison @ Washington St Cougars | **AWAY** (+10.5) | **UNDER** (151.0) | 47% |
| Florida Gulf Coast Eagles @ Pepperdine Waves | **AWAY** (+9.0) | **OVER** (149.0) | 32% |
| Denver Pioneers @ SIU-Edwardsville Cougars | **HOME** (-1.5) | **OVER** (135.5) | 57% |
| Saint Mary's Gaels @ Oklahoma St Cowboys | **AWAY** (+7.0) | **UNDER** (158.5) | 43% |
| Idaho State Bengals @ Utah Tech Trailblazers | **HOME** (-3.5) | **OVER** (152.5) | 42% |
| UAB Blazers @ Troy Trojans | **HOME** (+2.5) | **UNDER** (148.0) | 49% |
| New Hampshire Wildcats @ Boston Univ. Terriers | **AWAY** (+9.0) | **OVER** (136.0) | 61% |
| Santa Clara Broncos @ Grand Canyon Antelopes | **AWAY** (+7.5) | **UNDER** (164.5) | 68% |
| Fairfield Stags @ Merrimack Warriors | **AWAY** (+6.0) | **OVER** (128.5) | 45% |
| Idaho Vandals @ Portland St Vikings | **AWAY** (+6.5) | **UNDER** (149.5) | 69% |
| North Dakota Fighting Hawks @ UTEP Miners | **AWAY** (+12.0) | **UNDER** (145.5) | 45% |
| Pacific Tigers @ Stanford Cardinal | **AWAY** (+11.0) | **OVER** (132.5) | 35% |
| Villanova Wildcats @ Saint Joseph's Hawks | **HOME** (+10.0) | **UNDER** (147.0) | 53% |
| Marist Red Foxes @ Iona Gaels | **AWAY** (+5.0) | **OVER** (127.0) | 45% |
| Boise State Broncos @ Wichita St Shockers | **AWAY** (+4.5) | **UNDER** (160.0) | 68% |
| South Dakota St Jackrabbits @ Abilene Christian Wildcats | **HOME** (-2.5) | **UNDER** (146.5) | 54% |
| Army Knights @ Albany Great Danes | **HOME** (-2.5) | **OVER** (139.5) | 62% |
| Florida Int'l Golden Panthers @ Jacksonville Dolphins | **HOME** (+4.0) | **UNDER** (158.0) | 60% |
| Ohio Bobcats @ Central Michigan Chippewas | **HOME** (+3.0) | **UNDER** (160.0) | 39% |
| Kansas Jayhawks @ Missouri Tigers | **HOME** (+6.0) | **UNDER** (155.0) | 59% |
| Charleston Southern Buccaneers @ South Carolina St Bulldogs | **HOME** (+1.0) | **UNDER** (150.0) | 22% |
| Siena Saints @ Quinnipiac Bobcats | **HOME** (+2.5) | **UNDER** (161.0) | 65% |
| Miami (OH) RedHawks @ Buffalo Bulls | **HOME** (+6.5) | **OVER** (155.5) | 35% |
| SMU Mustangs @ DePaul Blue Demons | **AWAY** (+7.5) | **UNDER** (143.5) | 37% |
| Kent State Golden Flashes @ Toledo Rockets | **HOME** (-1.5) | **OVER** (153.0) | 32% |
| Davidson Wildcats @ Charleston Cougars | **AWAY** (-1.5) | **UNDER** (147.5) | 55% |
| Murray St Racers @ Georgia Tech Yellow Jackets | **HOME** (+8.5) | **UNDER** (167.5) | 30% |
| UT Rio Grande Valley Vaqueros @ New Orleans Privateers | **HOME** (+4.0) | **OVER** (147.5) | 31% |
| CSU Northridge Matadors @ CSU Bakersfield Roadrunners | **HOME** (+1.0) | **OVER** (162.0) | 25% |
| Washington Huskies @ Utah Utes | **HOME** (-1.5) | **OVER** (140.5) | 22% |
| Winthrop Eagles @ Coastal Carolina Chanticleers | **AWAY** (+3.5) | **UNDER** (158.0) | 44% |
| UTSA Roadrunners @ South Alabama Jaguars | **AWAY** (+5.5) | **OVER** (142.5) | 29% |
| Gonzaga Bulldogs @ UCLA Bruins | **HOME** (-1.5) | **UNDER** (152.5) | 48% |
| Princeton Tigers @ Northeastern Huskies | **HOME** (+1.0) | **UNDER** (146.0) | 17% |
| Mt. St. Mary's Mountaineers @ Canisius Golden Griffins | **HOME** (+2.5) | **UNDER** (138.5) | 38% |
| USC Trojans @ Oregon Ducks | **HOME** (+5.0) | **UNDER** (153.5) | 37% |
| Bethune-Cookman Wildcats @ Marshall Thundering Herd | **AWAY** (+6.5) | **OVER** (152.5) | 35% |
| Sacred Heart Pioneers @ Saint Peter's Peacocks | **HOME** (+1.0) | **OVER** (134.5) | 36% |
| Montana St Bobcats @ Northern Arizona Lumberjacks | **HOME** (+6.5) | **UNDER** (140.0) | 7% |
| Rider Broncs @ Niagara Purple Eagles | **AWAY** (+5.5) | **UNDER** (141.5) | 26% |
| Eastern Washington Eagles @ N Colorado Bears | **HOME** (+1.5) | **OVER** (153.5) | 11% |
| Temple Owls @ Pennsylvania Quakers | **HOME** (+2.0) | **UNDER** (152.0) | 41% |
| Louisiana Tech Bulldogs @ Jacksonville St Gamecocks | **AWAY** (+3.0) | **UNDER** (134.0) | 14% |
| Arizona St Sun Devils @ Oklahoma Sooners | **HOME** | - | 50% |
| Dayton Flyers @ Florida St Seminoles | **HOME** | - | 50% |
| Providence Friars @ Rhode Island Rams | **HOME** | - | 50% |
| Wisconsin Badgers @ Marquette Golden Eagles | **AWAY** | - | 50% |
| TCU Horned Frogs @ Notre Dame Fighting Irish | **HOME** | - | 50% |

> 📈 *ATS = Against The Spread (with Vegas lines). Updated daily via GitHub Actions.*

<!-- ACCURACY_STATS_END -->

<!-- RANKINGS_START -->

### 🏆 Top 25 Team Rankings

*Updated: December 05, 2026*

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

