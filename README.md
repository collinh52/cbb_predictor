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

**Last Updated**: December 12, 2026 at 04:52 AM

![ATS Accuracy](https://img.shields.io/badge/ATS_Record-50.5%25-yellowgreen)

#### 🏆 Rolling ATS Performance

| Timeframe | ATS Record | Accuracy |
|-----------|------------|----------|
| **Latest** (2026-12-10) | 1-0 | **100.0%** |
| **Last 7 Days** | 14-21 | **40.0%** |
| **Last 30 Days** | 62-60 | **50.8%** |
| **All-Time** | 838-823 | **50.5%** |

**Over/Under Accuracy**: 51.8%

#### 🎯 Accuracy by Confidence (ATS)

| Confidence | Record | Accuracy |
|------------|--------|----------|
| **50%+** | 290-278 | **51.1%** |
| **60%+** | 142-124 | **53.4%** |
| **70%+** | 55-45 | **55.0%** |
| **80%+** | 21-15 | **58.3%** |

#### 🏀 ATS Accuracy by Conference

| Conference | Record | Accuracy |
|------------|--------|----------|
| Big South | 28-9 | **75.7%** |
| Mountain West | 48-29 | **62.3%** |
| United Athletic | 23-15 | **60.5%** |
| Southern | 26-18 | **59.1%** |
| Patriot League | 17-12 | **58.6%** |
| West Coast | 29-21 | **58.0%** |
| Summit League | 17-13 | **56.7%** |
| Atlantic Coast | 60-48 | **55.6%** |
| Mid-Eastern Athletic | 23-19 | **54.8%** |
| Ohio Valley | 26-23 | **53.1%** |
| Atlantic 10 | 44-39 | **53.0%** |
| Missouri Valley | 28-25 | **52.8%** |
| Mid-American | 38-35 | **52.1%** |
| Southwestern Athletic | 26-24 | **52.0%** |
| Big 12 | 57-53 | **51.8%** |
| Big East | 33-32 | **50.8%** |
| America East | 19-19 | **50.0%** |
| Southland | 23-23 | **50.0%** |
| Southeastern | 59-62 | **48.8%** |
| Conference USA | 27-29 | **48.2%** |
| Metro | 27-31 | **46.6%** |
| Big West | 27-32 | **45.8%** |
| Big Ten | 58-72 | **44.6%** |
| Sun Belt | 26-33 | **44.1%** |
| Horizon League | 19-25 | **43.2%** |
| Atlantic Sun | 25-33 | **43.1%** |
| Northeast | 14-19 | **42.4%** |
| Coastal Athletic Association | 25-34 | **42.4%** |
| Ivy League | 12-17 | **41.4%** |
| Big Sky | 22-34 | **39.3%** |
| American | 25-42 | **37.3%** |

> *A game counts for a conference if either team is a member.*

#### Combined Statistics

- **Total Predictions**: 1661
- **Overall Winner Accuracy**: 50.5%

#### 📅 Predictions for Today (2026-12-12)

| Matchup | Spread Pick | Total Pick | Confidence |
|---------|-------------|------------|------------|
| Sam Houston St Bearkats @ Nevada Wolf Pack | **HOME** (-14.5) | **UNDER** (153.0) | 85% |
| IUPUI Jaguars @ Loyola (Chi) Ramblers | **HOME** (-12.5) | **UNDER** (151.5) | 89% |
| West Georgia Wolves @ Vanderbilt Commodores | **AWAY** (+42.0) | **UNDER** (158.0) | 65% |
| UMKC Kangaroos @ SE Missouri St Redhawks | **HOME** (-2.0) | **UNDER** (149.5) | 85% |
| Georgia Tech Yellow Jackets @ Florida Gators | **AWAY** (+23.5) | **UNDER** (155.5) | 48% |
| Winthrop Eagles @ Utah State Aggies | **AWAY** (+32.0) | **UNDER** (172.0) | 94% |
| Princeton Tigers @ LIU Sharks | **AWAY** (-5.5) | **UNDER** (144.0) | 82% |
| Merrimack Warriors @ Michigan St Spartans | **AWAY** (+28.5) | **OVER** (133.0) | 64% |
| Tennessee Tech Golden Eagles @ Arizona Wildcats | **AWAY** (+24.0) | **UNDER** (174.0) | 95% |
| Arkansas St Red Wolves @ St. Thomas (MN) Tommies | **AWAY** (+2.0) | **UNDER** (168.0) | 88% |
| Penn State Nittany Lions @ Illinois Fighting Illini | **AWAY** (+30.0) | **UNDER** (174.0) | 95% |
| Florida A&M Rattlers @ Tulsa Golden Hurricane | **AWAY** (+32.0) | **OVER** (143.0) | 70% |
| UL Monroe Warhawks @ Ole Miss Rebels | **AWAY** (+30.5) | **OVER** (150.5) | 49% |
| CSU Fullerton Titans @ BYU Cougars | **AWAY** (+22.0) | **UNDER** (172.0) | 75% |
| Mercyhurst Lakers @ Syracuse Orange | **AWAY** (+23.5) | **OVER** (135.0) | 85% |
| Indiana St Sycamores @ Oregon Ducks | **AWAY** (+20.0) | **UNDER** (146.5) | 74% |
| Miami (OH) RedHawks @ High Point Panthers | **HOME** (-9.0) | **OVER** (156.0) | 77% |
| Youngstown St Penguins @ South Carolina Gamecocks | **AWAY** (+18.0) | **UNDER** (143.0) | 65% |
| Northwestern Wildcats @ Michigan Wolverines | **AWAY** (+17.5) | **UNDER** (150.5) | 80% |
| Florida Int'l Golden Panthers @ Xavier Musketeers | **AWAY** (+23.0) | **UNDER** (168.0) | 50% |
| Canisius Golden Griffins @ Duquesne Dukes | **AWAY** (+21.5) | **UNDER** (136.5) | 52% |
| South Carolina Upstate Spartans @ Davidson Wildcats | **AWAY** (+22.0) | **UNDER** (138.5) | 76% |
| North Carolina A&T Aggies @ Furman Paladins | **HOME** (-11.5) | **UNDER** (147.0) | 50% |
| Stonehill Skyhawks @ UMass Lowell River Hawks | **HOME** (-10.5) | **OVER** (138.0) | 56% |
| UCF Knights @ Indiana Hoosiers | **AWAY** (+12.5) | **UNDER** (157.5) | 64% |
| Southern Utah Thunderbirds @ San José St Spartans | **AWAY** (+14.0) | **OVER** (151.0) | 81% |
| Texas A&M-CC Islanders @ Boise State Broncos | **AWAY** (+16.0) | **UNDER** (156.5) | 89% |
| DePaul Blue Demons @ Saint Louis Billikens | **HOME** (-2.0) | **UNDER** (148.0) | 77% |
| Old Dominion Monarchs @ George Mason Patriots | **AWAY** (+11.0) | **OVER** (127.0) | 86% |
| SE Louisiana Lions @ Hawai'i Rainbow Warriors | **AWAY** (+11.0) | **OVER** (136.0) | 59% |
| UC Riverside Highlanders @ California Golden Bears | **AWAY** (+16.5) | **UNDER** (151.0) | 52% |
| UAB Blazers @ Western Kentucky Hilltoppers | **HOME** (-7.0) | **UNDER** (157.5) | 64% |
| Louisiana Ragin' Cajuns @ Oral Roberts Golden Eagles | **HOME** (-6.0) | **OVER** (134.0) | 65% |
| Clemson Tigers @ TCU Horned Frogs | **AWAY** (+10.0) | **UNDER** (146.0) | 78% |
| Massachusetts Minutemen @ Kent State Golden Flashes | **HOME** (-5.5) | **OVER** (145.5) | 88% |
| Central Arkansas Bears @ Colorado Buffaloes | **AWAY** (+11.0) | **OVER** (147.5) | 73% |
| Florida St Seminoles @ Texas A&M Aggies | **HOME** (-5.0) | **UNDER** (172.5) | 75% |
| Elon Phoenix @ Richmond Spiders | **AWAY** (+8.0) | **UNDER** (147.0) | 48% |
| Seton Hall Pirates @ Rutgers Scarlet Knights | **HOME** (-2.5) | **UNDER** (140.5) | 68% |
| Missouri St Bears @ Tarleton State Texans | **AWAY** (+7.5) | **OVER** (136.0) | 54% |
| Washington St Cougars @ UNLV Rebels | **HOME** (-5.5) | **OVER** (155.5) | 48% |
| VCU Rams @ Florida Atlantic Owls | **HOME** (+10.0) | **UNDER** (154.0) | 57% |
| Murray St Racers @ Santa Clara Broncos | **HOME** (+3.5) | **OVER** (166.5) | 45% |
| Gonzaga Bulldogs @ Creighton Bluejays | **AWAY** (-1.5) | **UNDER** (159.5) | 82% |
| Arkansas-Pine Bluff Golden Lions @ Eastern Illinois Panthers | **AWAY** (+14.0) | **OVER** (144.0) | 43% |
| Utah Valley Wolverines @ Pacific Tigers | **HOME** (-3.5) | **UNDER** (140.0) | 41% |
| Chicago St Cougars @ Valparaiso Beacons | **AWAY** (+15.0) | **OVER** (138.5) | 42% |
| North Dakota Fighting Hawks @ CSU Northridge Matadors | **AWAY** (+9.5) | **UNDER** (166.0) | 61% |
| Butler Bulldogs @ Providence Friars | **AWAY** (+7.0) | **OVER** (151.0) | 72% |
| Yale Bulldogs @ UC Santa Barbara Gauchos | **AWAY** (+7.5) | **OVER** (133.5) | 64% |
| Fort Wayne Mastodons @ Buffalo Bulls | **AWAY** (+7.0) | **UNDER** (145.0) | 46% |
| UMBC Retrievers @ Wagner Seahawks | **AWAY** (-1.0) | **OVER** (134.0) | 40% |
| Montana Grizzlies @ Cal Poly Mustangs | **HOME** (-4.0) | **OVER** (153.5) | 58% |
| Idaho Vandals @ South Dakota St Jackrabbits | **HOME** (-4.0) | **UNDER** (145.5) | 51% |
| Saint Mary's Gaels @ New Mexico Lobos | **AWAY** (+5.0) | **UNDER** (157.0) | 70% |
| Toledo Rockets @ Western Michigan Broncos | **HOME** (-3.0) | **OVER** (149.5) | 35% |
| UIC Flames @ Milwaukee Panthers | **HOME** (+5.5) | **UNDER** (143.5) | 32% |
| Northern Illinois Huskies @ Lindenwood Lions | **HOME** (+5.5) | **UNDER** (144.5) | 46% |
| Dartmouth Big Green @ New Hampshire Wildcats | **HOME** (+1.0) | **OVER** (141.0) | 50% |
| Central Michigan Chippewas @ Eastern Michigan Eagles | **AWAY** (+6.5) | **UNDER** (144.5) | 39% |
| Campbell Fighting Camels @ Gardner-Webb Bulldogs | **HOME** (+8.0) | **OVER** (146.0) | 46% |
| Stephen F. Austin Lumberjacks @ Louisiana Tech Bulldogs | **HOME** (-1.0) | **UNDER** (140.0) | 53% |
| North Florida Ospreys @ South Dakota Coyotes | **AWAY** (+7.5) | **OVER** (157.0) | 32% |
| East Tennessee St Buccaneers @ Jacksonville St Gamecocks | **AWAY** (-1.0) | **OVER** (134.5) | 26% |
| Hofstra Pride @ Quinnipiac Bobcats | **HOME** (+3.0) | **OVER** (134.0) | 33% |
| Norfolk St Spartans @ Hampton Pirates | **AWAY** (+5.5) | **OVER** (133.0) | 66% |
| Longwood Lancers @ Delaware St Hornets | **HOME** (+6.0) | **UNDER** (147.0) | 49% |
| Texas Southern Tigers @ Georgia St Panthers | **AWAY** (+13.5) | **UNDER** (151.5) | 21% |
| Siena Saints @ Albany Great Danes | **HOME** (+11.0) | **UNDER** (167.5) | 63% |
| South Florida Bulls @ Dayton Flyers | **AWAY** (+2.5) | **UNDER** (154.0) | 54% |
| Minnesota Golden Gophers @ SMU Mustangs | **HOME** (+1.5) | **UNDER** (147.0) | 37% |
| Wisconsin Badgers @ Villanova Wildcats | **AWAY** (+4.0) | **OVER** (144.5) | 40% |
| Boston Univ. Terriers @ Maine Black Bears | **HOME** (+6.0) | **UNDER** (139.0) | 26% |
| Rhode Island Rams @ Tulane Green Wave | **HOME** (+4.0) | **UNDER** (147.0) | 52% |
| San Francisco Dons @ Fresno St Bulldogs | **AWAY** (+2.0) | **UNDER** (144.5) | 13% |
| Southern Illinois Salukis @ Arkansas-Little Rock Trojans | **HOME** (+4.5) | **UNDER** (153.5) | 58% |
| GW Revolutionaries @ Boston College Eagles | **AWAY** (+3.0) | **OVER** (137.0) | 27% |
| Nebraska Cornhuskers @ Missouri Tigers | **HOME** (+4.5) | **UNDER** (150.0) | 48% |
| Kansas Jayhawks @ UConn Huskies | **HOME** (+1.5) | **UNDER** (149.5) | 51% |
| La Salle Explorers @ Stony Brook Seawolves | **AWAY** (+3.0) | **OVER** (141.5) | 12% |
| St. Bonaventure Bonnies @ Temple Owls | **HOME** (+2.0) | **OVER** (144.0) | 7% |
| North Carolina Tar Heels @ Georgetown Hoyas | **AWAY** (+1.5) | **UNDER** (157.5) | 47% |
| UNC Wilmington Seahawks @ Georgia Southern Eagles | **HOME** (+7.0) | **UNDER** (162.5) | 48% |
| Samford Bulldogs @ Presbyterian Blue Hose | **HOME** (+2.5) | **UNDER** (152.0) | 18% |
| Oklahoma St Cowboys @ Oklahoma Sooners | **HOME** (+7.5) | **OVER** (149.5) | 49% |
| Ohio State Buckeyes @ Notre Dame Fighting Irish | **AWAY** (+1.5) | **OVER** (150.5) | 9% |
| Colgate Raiders @ Iona Gaels | **HOME** (+1.5) | **OVER** (129.5) | 49% |
| Mississippi St Bulldogs @ Marquette Golden Eagles | **AWAY** (+8.0) | **OVER** (143.0) | 24% |

> 📈 *ATS = Against The Spread (with Vegas lines). Updated daily via GitHub Actions.*

<!-- ACCURACY_STATS_END -->

<!-- RANKINGS_START -->

### 🏆 Top 25 Team Rankings

*Updated: December 12, 2026*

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

