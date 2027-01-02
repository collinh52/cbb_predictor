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

**Last Updated**: January 02, 2027 at 05:44 PM

![ATS Accuracy](https://img.shields.io/badge/ATS_Record-50.9%25-yellowgreen)

#### 🏆 Rolling ATS Performance

| Timeframe | ATS Record | Accuracy |
|-----------|------------|----------|
| **Latest** (2027-01-01) | 3-4 | **42.9%** |
| **Last 7 Days** | 38-25 | **60.3%** |
| **Last 30 Days** | 107-104 | **50.7%** |
| **All-Time** | 926-897 | **50.9%** |

**Over/Under Accuracy**: 52.6%

#### 🎯 Accuracy by Confidence (ATS)

| Confidence | Record | Accuracy |
|------------|--------|----------|
| **50%+** | 339-324 | **51.1%** |
| **60%+** | 174-156 | **52.7%** |
| **70%+** | 80-66 | **54.8%** |
| **80%+** | 33-24 | **57.9%** |

#### 🏀 ATS Accuracy by Conference

| Conference | Record | Accuracy |
|------------|--------|----------|
| Big South | 28-11 | **71.8%** |
| Mountain West | 50-31 | **61.7%** |
| Missouri Valley | 43-28 | **60.6%** |
| West Coast | 31-21 | **59.6%** |
| Patriot League | 19-13 | **59.4%** |
| United Athletic | 23-16 | **59.0%** |
| Summit League | 19-14 | **57.6%** |
| Mid-Eastern Athletic | 27-22 | **55.1%** |
| Atlantic Coast | 64-53 | **54.7%** |
| Southern | 31-26 | **54.4%** |
| Ohio Valley | 29-26 | **52.7%** |
| Atlantic 10 | 47-43 | **52.2%** |
| Big 12 | 60-55 | **52.2%** |
| Southwestern Athletic | 29-27 | **51.8%** |
| Southeastern | 67-63 | **51.5%** |
| Mid-American | 41-39 | **51.2%** |
| Southland | 29-28 | **50.9%** |
| Sun Belt | 36-36 | **50.0%** |
| Conference USA | 30-31 | **49.2%** |
| America East | 19-20 | **48.7%** |
| Big East | 39-42 | **48.1%** |
| Horizon League | 24-26 | **48.0%** |
| Metro | 30-35 | **46.2%** |
| Northeast | 16-20 | **44.4%** |
| Big Ten | 62-78 | **44.3%** |
| Atlantic Sun | 29-37 | **43.9%** |
| Big West | 28-37 | **43.1%** |
| Coastal Athletic Association | 26-37 | **41.3%** |
| Big Sky | 24-36 | **40.0%** |
| Ivy League | 12-18 | **40.0%** |
| American | 29-45 | **39.2%** |

> *A game counts for a conference if either team is a member.*

#### Combined Statistics

- **Total Predictions**: 1823
- **Overall Winner Accuracy**: 50.9%

#### 📅 Predictions for Today (2027-01-02)

| Matchup | Spread Pick | Total Pick | Confidence |
|---------|-------------|------------|------------|
| Nicholls St Colonels @ East Texas A&M Lions | **HOME** (-6.5) | **UNDER** (150.0) | 93% |
| Grambling St Tigers @ Prairie View Panthers | **HOME** (+4.0) | **UNDER** (143.0) | 71% |
| Austin Peay Governors @ West Florida Argonauts | **AWAY** (-1.5) | **OVER** (144.5) | 53% |
| Florida Int'l Golden Panthers @ Sam Houston St Bearkats | **AWAY** (+2.0) | **UNDER** (162.5) | 87% |
| Le Moyne Dolphins @ LIU Sharks | **AWAY** (+1.5) | **OVER** (141.0) | 61% |
| TCU Horned Frogs @ Houston Cougars | **HOME** (-13.5) | **UNDER** (143.5) | 76% |
| Loyola Marymount Lions @ Seattle Redhawks | **AWAY** (+12.5) | **UNDER** (143.5) | 68% |
| Stanford Cardinal @ Louisville Cardinals | **HOME** (-12.5) | **OVER** (142.5) | 62% |
| St. Bonaventure Bonnies @ Saint Louis Billikens | **HOME** (-9.5) | **OVER** (150.5) | 70% |
| SMU Mustangs @ Virginia Cavaliers | **AWAY** (+13.5) | **OVER** (145.5) | 55% |
| Indiana St Sycamores @ Illinois St Redbirds | **AWAY** (+12.5) | **UNDER** (143.0) | 60% |
| San Diego Toreros @ Saint Mary's Gaels | **AWAY** (+12.5) | **UNDER** (151.5) | 77% |
| Holy Cross Crusaders @ American Eagles | **AWAY** (+15.5) | **UNDER** (143.0) | 71% |
| Lamar Cardinals @ McNeese Cowboys | **HOME** (-10.0) | **UNDER** (161.5) | 95% |
| South Carolina St Bulldogs @ Howard Bison | **AWAY** (+11.5) | **UNDER** (147.5) | 83% |
| Eastern Kentucky Colonels @ Queens University Royals | **AWAY** (+12.0) | **OVER** (166.5) | 59% |
| North Dakota Fighting Hawks @ UNLV Rebels | **AWAY** (+15.5) | **UNDER** (157.5) | 56% |
| Western Michigan Broncos @ Akron Zips | **HOME** (-9.0) | **OVER** (150.5) | 54% |
| Clemson Tigers @ NC State Wolfpack | **HOME** (-7.5) | **OVER** (142.5) | 64% |
| SE Louisiana Lions @ Stephen F. Austin Lumberjacks | **AWAY** (+11.5) | **UNDER** (146.5) | 85% |
| N Colorado Bears @ Montana St Bobcats | **AWAY** (+13.0) | **UNDER** (153.5) | 60% |
| Maine Black Bears @ Bryant Bulldogs | **AWAY** (+9.0) | **OVER** (129.5) | 55% |
| Maryland-Eastern Shore Hawks @ Morgan St Bears | **HOME** (-8.5) | **OVER** (136.0) | 80% |
| Denver Pioneers @ San Francisco Dons | **HOME** (-8.5) | **OVER** (137.5) | 92% |
| Grand Canyon Antelopes @ UC Davis Aggies | **HOME** (+13.5) | **UNDER** (156.5) | 86% |
| Buffalo Bulls @ Kent State Golden Flashes | **HOME** (-7.0) | **OVER** (144.0) | 81% |
| Bethune-Cookman Wildcats @ Florida A&M Rattlers | **HOME** (+16.5) | **OVER** (142.0) | 55% |
| New Mexico Lobos @ UTEP Miners | **HOME** (+11.0) | **UNDER** (146.5) | 53% |
| Saint Joseph's Hawks @ GW Revolutionaries | **AWAY** (+8.0) | **OVER** (144.0) | 52% |
| Northeastern Huskies @ UNC Wilmington Seahawks | **AWAY** (+11.5) | **UNDER** (156.5) | 68% |
| Elon Phoenix @ William & Mary Tribe | **AWAY** (+8.0) | **UNDER** (161.0) | 63% |
| Southern Utah Thunderbirds @ Idaho Vandals | **AWAY** (+8.5) | **UNDER** (153.0) | 46% |
| Arkansas-Pine Bluff Golden Lions @ Alabama A&M Bulldogs | **AWAY** (+12.5) | **OVER** (141.0) | 68% |
| Colorado Buffaloes @ Oklahoma St Cowboys | **AWAY** (+12.5) | **OVER** (155.5) | 81% |
| Eastern Michigan Eagles @ Miami (OH) RedHawks | **AWAY** (+8.0) | **OVER** (145.0) | 60% |
| Missouri St Bears @ New Mexico St Aggies | **AWAY** (+10.5) | **OVER** (137.0) | 67% |
| Middle Tennessee Blue Raiders @ Kennesaw St Owls | **HOME** (-5.5) | **OVER** (147.0) | 62% |
| North Carolina A&T Aggies @ Charleston Cougars | **AWAY** (+12.0) | **UNDER** (158.5) | 72% |
| Southern Indiana Screaming Eagles @ SE Missouri St Redhawks | **AWAY** (+7.5) | **UNDER** (146.0) | 78% |
| NJIT Highlanders @ UMBC Retrievers | **HOME** (-4.0) | **UNDER** (143.0) | 55% |
| Incarnate Word Cardinals @ Houston Christian Huskies | **AWAY** (+8.5) | **UNDER** (143.0) | 62% |
| Delaware Blue Hens @ Liberty Flames | **AWAY** (+9.5) | **OVER** (143.5) | 45% |
| Bucknell Bison @ Navy Midshipmen | **HOME** (-2.5) | **OVER** (131.0) | 60% |
| Tennessee St Tigers @ Eastern Illinois Panthers | **HOME** (+13.0) | **OVER** (146.0) | 44% |
| Vermont Catamounts @ Binghamton Bearcats | **HOME** (+9.0) | **OVER** (137.5) | 38% |
| CSU Northridge Matadors @ Utah Valley Wolverines | **HOME** (-3.5) | **OVER** (159.0) | 39% |
| Southern Jaguars @ Texas Southern Tigers | **HOME** (-3.5) | **UNDER** (156.5) | 44% |
| New Orleans Privateers @ Northwestern St Demons | **AWAY** (+10.0) | **UNDER** (137.5) | 45% |
| South Alabama Jaguars @ Appalachian St Mountaineers | **HOME** (-5.5) | **OVER** (135.0) | 42% |
| Evansville Purple Aces @ Northern Iowa Panthers | **HOME** (-5.0) | **UNDER** (149.5) | 81% |
| Southern Miss Golden Eagles @ Georgia Southern Eagles | **HOME** (-3.0) | **UNDER** (158.0) | 51% |
| North Alabama Lions @ Lipscomb Bisons | **HOME** (-4.5) | **UNDER** (161.5) | 82% |
| VMI Keydets @ Western Carolina Catamounts | **AWAY** (+8.5) | **UNDER** (150.5) | 45% |
| Hawai'i Rainbow Warriors @ San José St Spartans | **HOME** (-3.5) | **OVER** (146.5) | 52% |
| Dayton Flyers @ Davidson Wildcats | **AWAY** (+5.5) | **UNDER** (138.5) | 73% |
| Illinois Fighting Illini @ Wisconsin Badgers | **HOME** (+14.5) | **UNDER** (167.5) | 61% |
| Texas A&M-CC Islanders @ UT Rio Grande Valley Vaqueros | **HOME** (-2.5) | **UNDER** (141.5) | 37% |
| North Carolina Central Eagles @ Norfolk St Spartans | **AWAY** (+7.5) | **OVER** (143.0) | 62% |
| Ohio Bobcats @ Bowling Green Falcons | **HOME** (+0.0) | **UNDER** (160.5) | 60% |
| Auburn Tigers @ Texas A&M Aggies | **HOME** (-3.5) | **UNDER** (165.5) | 53% |
| Western Kentucky Hilltoppers @ Jacksonville St Gamecocks | **HOME** (+6.5) | **OVER** (142.5) | 41% |
| UT-Arlington Mavericks @ Stetson Hatters | **HOME** (-1.5) | **UNDER** (155.0) | 77% |
| East Carolina Pirates @ UAB Blazers | **AWAY** (+7.0) | **OVER** (147.0) | 46% |
| Wofford Terriers @ UNC Greensboro Spartans | **HOME** (+0.0) | **OVER** (150.0) | 62% |
| Troy Trojans @ James Madison Dukes | **AWAY** (+10.0) | **UNDER** (144.0) | 32% |
| Utah Tech Trailblazers @ Eastern Washington Eagles | **AWAY** (+5.0) | **UNDER** (164.5) | 46% |
| Delaware St Hornets @ Coppin St Eagles | **HOME** (-1.5) | **UNDER** (134.0) | 49% |
| Virginia Tech Hokies @ Wake Forest Demon Deacons | **HOME** (-1.5) | **OVER** (149.5) | 38% |
| Central Connecticut St Blue Devils @ Chicago St Cougars | **HOME** (+0.0) | **OVER** (125.5) | 67% |
| Jacksonville Dolphins @ Abilene Christian Wildcats | **AWAY** (+5.0) | **UNDER** (144.0) | 59% |
| Santa Clara Broncos @ Pacific Tigers | **HOME** (+7.5) | **UNDER** (153.5) | 52% |
| UTSA Roadrunners @ Temple Owls | **AWAY** (+10.0) | **UNDER** (151.0) | 51% |
| Ball State Cardinals @ Massachusetts Minutemen | **AWAY** (+8.5) | **UNDER** (144.0) | 24% |
| Wagner Seahawks @ Stonehill Skyhawks | **HOME** (-1.5) | **OVER** (126.5) | 33% |
| Stony Brook Seawolves @ Hofstra Pride | **HOME** (+4.0) | **OVER** (129.5) | 46% |
| Southern Illinois Salukis @ Valparaiso Beacons | **AWAY** (+5.0) | **UNDER** (158.5) | 70% |
| West Georgia Wolves @ Bellarmine Knights | **HOME** (-2.5) | **OVER** (144.5) | 61% |
| Drexel Dragons @ Hampton Pirates | **HOME** (+0.0) | **UNDER** (135.5) | 39% |
| Tennessee Tech Golden Eagles @ Furman Paladins | **HOME** (+1.5) | **UNDER** (171.0) | 66% |
| Colgate Raiders @ Lafayette Leopards | **HOME** (+5.0) | **OVER** (142.5) | 39% |
| George Mason Patriots @ Rhode Island Rams | **HOME** (+5.5) | **UNDER** (137.5) | 63% |
| Cal Poly Mustangs @ Cal Baptist Lancers | **HOME** (+1.0) | **UNDER** (155.0) | 23% |
| East Tennessee St Buccaneers @ Samford Bulldogs | **HOME** (+0.0) | **UNDER** (147.5) | 16% |
| Louisiana Ragin' Cajuns @ Georgia St Panthers | **AWAY** (+5.5) | **OVER** (132.0) | 41% |
| Providence Friars @ DePaul Blue Demons | **HOME** (-1.5) | **OVER** (140.5) | 34% |
| Portland St Vikings @ Montana Grizzlies | **HOME** (+2.5) | **UNDER** (146.5) | 41% |
| UL Monroe Warhawks @ Coastal Carolina Chanticleers | **AWAY** (+9.5) | **OVER** (144.0) | 28% |
| Fordham Rams @ La Salle Explorers | **HOME** (+3.5) | **UNDER** (144.0) | 51% |
| Boston Univ. Terriers @ Lehigh Mountain Hawks | **HOME** (+4.5) | **OVER** (145.5) | 20% |
| Miami Hurricanes @ Pittsburgh Panthers | **HOME** (+5.5) | **UNDER** (150.5) | 42% |
| Toledo Rockets @ Central Michigan Chippewas | **HOME** (+4.5) | **UNDER** (156.0) | 30% |
| BYU Cougars @ Arizona St Sun Devils | **HOME** (+1.5) | **OVER** (152.5) | 19% |
| Miss Valley St Delta Devils @ Alabama St Hornets | **AWAY** (+2.5) | **OVER** (133.5) | 32% |
| Oregon Ducks @ Penn State Nittany Lions | **HOME** (+2.5) | **UNDER** (154.5) | 49% |
| UC Irvine Anteaters @ CSU Fullerton Titans | **HOME** (+3.0) | **UNDER** (160.5) | 45% |
| CSU Bakersfield Roadrunners @ Sacramento St Hornets | **AWAY** (+1.5) | **OVER** (151.5) | 37% |
| Jackson St Tigers @ Alcorn St Braves | **HOME** (+5.0) | **UNDER** (151.0) | 13% |
| North Florida Ospreys @ Tarleton State Texans | **AWAY** (+3.5) | **UNDER** (162.0) | 39% |
| Army Knights @ Loyola (MD) Greyhounds | **HOME** (+2.0) | **OVER** (139.5) | 53% |
| SIU-Edwardsville Cougars @ Western Illinois Leathernecks | **HOME** (+5.0) | **UNDER** (132.0) | 11% |
| Vanderbilt Commodores @ Tennessee Volunteers | **HOME** (+2.5) | **UNDER** (145.5) | 11% |
| Mercyhurst Lakers @ New Haven Chargers | **HOME** (+3.0) | **OVER** (128.5) | 15% |
| Tenn-Martin Skyhawks @ Lindenwood Lions | **HOME** (+5.5) | **UNDER** (147.0) | 50% |
| Northern Arizona Lumberjacks @ Idaho State Bengals | **HOME** (+1.5) | **UNDER** (144.5) | 11% |
| Chattanooga Mocs @ The Citadel Bulldogs | **HOME** (+6.5) | **OVER** (143.5) | 29% |
| UC San Diego Tritons @ Long Beach St 49ers | **HOME** (+1.5) | **UNDER** (146.5) | 29% |
| Pepperdine Waves @ Portland Pilots | **HOME** (+6.0) | **UNDER** (152.5) | 5% |
| Loyola (Chi) Ramblers @ Richmond Spiders | **AWAY** (-0.0) | **UNDER** (147.0) | 30% |
| Louisiana Tech Bulldogs @ Old Dominion Monarchs | **AWAY** (+3.0) | **OVER** (133.0) | 37% |
| Nevada Wolf Pack @ Wyoming Cowboys | **HOME** (+0.0) | **UNDER** (148.5) | 26% |
| Arkansas St Red Wolves @ Marshall Thundering Herd | **HOME** (+1.0) | **UNDER** (170.0) | 5% |
| UC Santa Barbara Gauchos @ UC Riverside Highlanders | **HOME** (+8.0) | **OVER** (141.5) | 11% |
| Florida Gulf Coast Eagles @ Arkansas-Little Rock Trojans | **AWAY** (+2.5) | **UNDER** (154.0) | 39% |
| North Carolina Tar Heels @ Boston College Eagles | **AWAY** (+1.5) | **UNDER** (144.5) | 20% |

> 📈 *ATS = Against The Spread (with Vegas lines). Updated daily via GitHub Actions.*

<!-- ACCURACY_STATS_END -->

<!-- RANKINGS_START -->

### 🏆 Top 25 Team Rankings

*Updated: January 02, 2027*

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

