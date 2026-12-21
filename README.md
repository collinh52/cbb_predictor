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

**Last Updated**: December 21, 2026 at 08:38 PM

![ATS Accuracy](https://img.shields.io/badge/ATS_Record-50.7%25-yellowgreen)

#### 🏆 Rolling ATS Performance

| Timeframe | ATS Record | Accuracy |
|-----------|------------|----------|
| **Latest** (2026-12-20) | 1-3 | **25.0%** |
| **Last 7 Days** | 33-20 | **62.3%** |
| **Last 30 Days** | 83-79 | **51.2%** |
| **All-Time** | 878-853 | **50.7%** |

**Over/Under Accuracy**: 52.2%

#### 🎯 Accuracy by Confidence (ATS)

| Confidence | Record | Accuracy |
|------------|--------|----------|
| **50%+** | 314-300 | **51.1%** |
| **60%+** | 158-139 | **53.2%** |
| **70%+** | 65-55 | **54.2%** |
| **80%+** | 27-22 | **55.1%** |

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
| Atlantic Coast | 64-51 | **55.7%** |
| Ohio Valley | 27-24 | **52.9%** |
| Atlantic 10 | 46-42 | **52.3%** |
| Big 12 | 59-54 | **52.2%** |
| Mid-Eastern Athletic | 24-22 | **52.2%** |
| Southland | 27-25 | **51.9%** |
| Southwestern Athletic | 28-26 | **51.9%** |
| Mid-American | 41-39 | **51.2%** |
| Big East | 36-35 | **50.7%** |
| America East | 19-19 | **50.0%** |
| Southeastern | 61-62 | **49.6%** |
| Sun Belt | 33-36 | **47.8%** |
| Conference USA | 27-30 | **47.4%** |
| Big West | 28-33 | **45.9%** |
| Metro | 27-33 | **45.0%** |
| Atlantic Sun | 28-35 | **44.4%** |
| Northeast | 16-20 | **44.4%** |
| Horizon League | 20-25 | **44.4%** |
| Big Ten | 60-76 | **44.1%** |
| Coastal Athletic Association | 26-35 | **42.6%** |
| Ivy League | 12-17 | **41.4%** |
| Big Sky | 22-35 | **38.6%** |
| American | 25-42 | **37.3%** |

> *A game counts for a conference if either team is a member.*

#### Combined Statistics

- **Total Predictions**: 1731
- **Overall Winner Accuracy**: 50.7%

#### 📅 Predictions for Today (2026-12-21)

| Matchup | Spread Pick | Total Pick | Confidence |
|---------|-------------|------------|------------|
| Florida A&M Rattlers @ Florida Gators | **AWAY** (+46.5) | **UNDER** (147.5) | 52% |
| Detroit Mercy Titans @ Michigan Wolverines | **AWAY** (+36.0) | **UNDER** (162.5) | 88% |
| West Florida Argonauts @ North Alabama Lions | **HOME** (-3.0) | **UNDER** (144.5) | 74% |
| Loyola (MD) Greyhounds @ High Point Panthers | **AWAY** (+30.5) | **OVER** (149.0) | 80% |
| Northern Arizona Lumberjacks @ Iowa State Cyclones | **AWAY** (+27.5) | **UNDER** (137.0) | 56% |
| Indiana St Sycamores @ Kansas Jayhawks | **AWAY** (+30.5) | **UNDER** (154.5) | 87% |
| Milwaukee Panthers @ Vanderbilt Commodores | **AWAY** (+32.0) | **UNDER** (153.5) | 57% |
| UC Riverside Highlanders @ UCLA Bruins | **AWAY** (+31.0) | **UNDER** (155.5) | 75% |
| Sacred Heart Pioneers @ Kentucky Wildcats | **AWAY** (+29.0) | **UNDER** (154.5) | 55% |
| Prairie View Panthers @ Texas Longhorns | **AWAY** (+38.0) | **UNDER** (149.0) | 66% |
| Oakland Golden Grizzlies @ Michigan St Spartans | **AWAY** (+26.5) | **OVER** (148.5) | 74% |
| Southern Miss Golden Eagles @ Ole Miss Rebels | **AWAY** (+28.5) | **UNDER** (149.0) | 49% |
| South Carolina St Bulldogs @ West Virginia Mountaineers | **AWAY** (+34.5) | **UNDER** (137.5) | 92% |
| Louisiana Ragin' Cajuns @ LSU Tigers | **AWAY** (+28.0) | **OVER** (139.5) | 70% |
| Cal Baptist Lancers @ Purdue Boilermakers | **AWAY** (+22.5) | **OVER** (138.0) | 54% |
| Northern Illinois Huskies @ Arizona Wildcats | **AWAY** (+25.0) | **UNDER** (152.5) | 85% |
| The Citadel Bulldogs @ North Carolina Tar Heels | **AWAY** (+27.0) | **UNDER** (151.5) | 57% |
| Lindenwood Lions @ Kansas St Wildcats | **AWAY** (+18.5) | **OVER** (152.0) | 63% |
| North Dakota Fighting Hawks @ Colorado Buffaloes | **AWAY** (+20.0) | **OVER** (149.0) | 61% |
| Cleveland St Vikings @ Pittsburgh Panthers | **AWAY** (+25.5) | **OVER** (149.0) | 59% |
| Quinnipiac Bobcats @ Pepperdine Waves | **AWAY** (+14.5) | **OVER** (147.0) | 72% |
| Jacksonville St Gamecocks @ Wichita St Shockers | **AWAY** (+15.0) | **UNDER** (144.5) | 76% |
| GW Revolutionaries @ Utah State Aggies | **HOME** (-9.5) | **UNDER** (154.0) | 50% |
| Northeastern Huskies @ California Golden Bears | **AWAY** (+17.5) | **OVER** (153.5) | 59% |
| North Carolina A&T Aggies @ Charlotte 49ers | **AWAY** (+16.0) | **OVER** (142.5) | 72% |
| VMI Keydets @ Virginia Tech Hokies | **AWAY** (+28.0) | **UNDER** (148.0) | 52% |
| Colgate Raiders @ Clemson Tigers | **AWAY** (+12.5) | **OVER** (134.5) | 67% |
| Lafayette Leopards @ Richmond Spiders | **AWAY** (+13.0) | **UNDER** (147.0) | 59% |
| Omaha Mavericks @ Howard Bison | **HOME** (-3.5) | **UNDER** (142.5) | 50% |
| Towson Tigers @ UCF Knights | **AWAY** (+9.0) | **UNDER** (143.0) | 49% |
| Coastal Carolina Chanticleers @ William & Mary Tribe | **HOME** (-7.5) | **UNDER** (159.0) | 62% |
| Bradley Braves @ Northern Iowa Panthers | **HOME** (-4.5) | **OVER** (138.5) | 51% |
| Belmont Bruins @ Illinois St Redbirds | **AWAY** (+7.5) | **OVER** (140.0) | 77% |
| Bucknell Bison @ Hofstra Pride | **AWAY** (+7.0) | **OVER** (130.0) | 62% |
| CSU Bakersfield Roadrunners @ San Diego Toreros | **AWAY** (+9.0) | **OVER** (145.0) | 79% |
| Abilene Christian Wildcats @ Florida Gulf Coast Eagles | **HOME** (-4.5) | **UNDER** (149.5) | 80% |
| Green Bay Phoenix @ South Dakota St Jackrabbits | **HOME** (-5.0) | **UNDER** (144.5) | 49% |
| Tenn-Martin Skyhawks @ Davidson Wildcats | **AWAY** (+8.5) | **UNDER** (138.0) | 84% |
| Lamar Cardinals @ UT Rio Grande Valley Vaqueros | **HOME** (-1.5) | **UNDER** (154.0) | 82% |
| Buffalo Bulls @ Rhode Island Rams | **AWAY** (+7.5) | **UNDER** (143.0) | 58% |
| Lipscomb Bisons @ Austin Peay Governors | **AWAY** (+5.0) | **UNDER** (160.5) | 68% |
| Providence Friars @ Villanova Wildcats | **HOME** (-1.5) | **OVER** (141.0) | 75% |
| Tarleton State Texans @ Stetson Hatters | **HOME** (+0.0) | **UNDER** (148.5) | 47% |
| McNeese Cowboys @ East Texas A&M Lions | **HOME** (+10.0) | **UNDER** (149.5) | 73% |
| Western Kentucky Hilltoppers @ Tulane Green Wave | **HOME** (+10.0) | **OVER** (150.5) | 27% |
| SE Louisiana Lions @ Northwestern St Demons | **HOME** (-3.0) | **UNDER** (133.5) | 54% |
| Portland Pilots @ Long Beach St 49ers | **AWAY** (+2.0) | **OVER** (146.5) | 22% |
| Alabama Crimson Tide @ Iowa Hawkeyes | **HOME** (+2.0) | **OVER** (154.0) | 26% |
| Queens University Royals @ West Georgia Wolves | **HOME** (+6.5) | **UNDER** (163.0) | 26% |
| Stephen F. Austin Lumberjacks @ Texas A&M-CC Islanders | **HOME** (+1.0) | **UNDER** (143.5) | 50% |
| Wyoming Cowboys @ Loyola Marymount Lions | **HOME** (+7.0) | **UNDER** (141.5) | 27% |
| Duke Blue Devils @ Texas Tech Red Raiders | **HOME** (+3.5) | **UNDER** (140.5) | 23% |
| Tulsa Golden Hurricane @ San Francisco Dons | **HOME** (+3.5) | **OVER** (138.5) | 55% |
| Santa Clara Broncos @ Boise State Broncos | **AWAY** (+4.0) | **UNDER** (168.0) | 45% |
| New Mexico Lobos @ Oregon St Beavers | **HOME** (+2.0) | **UNDER** (166.0) | 52% |
| Cornell Big Red @ Monmouth Hawks | **AWAY** (+1.0) | **OVER** (156.5) | 22% |
| Stony Brook Seawolves @ Brown Bears | **HOME** (+5.5) | **UNDER** (140.0) | 4% |
| Kent State Golden Flashes @ UTEP Miners | **AWAY** (+3.5) | **OVER** (141.5) | 22% |
| Western Carolina Catamounts @ Wofford Terriers | **AWAY** (+1.0) | **OVER** (149.5) | 24% |

> 📈 *ATS = Against The Spread (with Vegas lines). Updated daily via GitHub Actions.*

<!-- ACCURACY_STATS_END -->

<!-- RANKINGS_START -->

### 🏆 Top 25 Team Rankings

*Updated: December 21, 2026*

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

