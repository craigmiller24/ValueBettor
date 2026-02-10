# Football Match Market Closing Line Value (CLV) Prediction
- Using 5 years of historical market odds data combining over 18000 matches across 12 of the worlds top (and most liquid leagues), this model attempts to generate a weighted market concensus to predict any given match's CLV.
- This model will later be used alongside a live Odds API to target +EV football bets
- These +EV bets will be optimally staked using 1/4 Kelly to manage bankroll
- The final system will allow the user to set alerts to notify them when a betting opportunity is found:
    
    Kickoff | HomeTeam | AwayTeam | Odds | +EV | OptimalStake | MinOdds | MinStake

    This notification will provide a direct link to the bet on the bookmakers site and will include a calculator that takes the current odds as input such that we can calculate our true optimal stake based on the odds we are getting before we actually execute the bet.

