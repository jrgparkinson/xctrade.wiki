Welcome to the xctrade wiki! Here you will find information about how the game works.

# Summary
The aim of this game is to make as much money as possible. The primary way to make money is to own shares in athletes who perform well in races. Every time an athlete races (in an approved race - see the "Races" tab), they earn a dividend for their shareholders based on how well they did. You can buy or sell your shares at any time, provided you offer a price that someone else is willing and able to match.

At the end of the season, all shares become effectively worthless as there are no races left in which athletes can earn dividends. The winner is the player who was the most cash left at this point.

## The app
The app is currently hosted for free at https://xctrade.herokuapp.com/. As a free app, there are several limitations, the first being that after periods of inactivity it will go to sleep, and the first person to visit it will have to wait ~20 seconds for the app to reboot.

## User accounts and privacy
To create a user account you need a Google account, which is used for authentication purposes. This way, we do not store any personal information like passwords. Your player name will initially be set to the name of your google account, but can be changed at any time.

# Nomenclature
* Volume - number of shares in an athlete
* Unit price - Price per unit volume of an athlete
* Value - value of an athlete, based on the volume-averaged unit price of the last two trades

All volumes and prices are given to 2 decimal places.

# Dividends
Dividends are calculated after each race that is listed under the "Races" tab. Different races are considered more or less prestigious, and will therefore award higher/lower dividends. The formula used to compute the dividend _D_ is based on linear interpolation of a runners position _p_ relative to the total number of competitors _N_:

_D = dmin + (dmax - dmin) * (N-p)/(N-1)_

where _dmin_ is the minimum dividend for the race, and _dmax_ is the maximum. This is the divdend paid per share owner, so if you owned 5 shares in an athlete and they finished first in a race with a max dividend of $100, you would earn $500.

Dividends are only computed and paid once the results master has put the results in the system. This may be a few days after the race actually happened - remember this if selling shares just after a race.

# Buying and selling
Shares can be bought or sold through the "Trade" tab. Select an athlete you want to trade, and place an order to buy or sell some volume at the price you want. Orders will be automatically filled as far as possible by matching against pre-existing orders. For example

You (player X) create an order to buy 2 shares of athlete A at $13 per share.
Player Y has already placed an order to sell 1.5 share of Athlete A $11 per share.
Player Z has already placed an order to sell 3 shares of Athlete A $14 per share.

=> You will end up selling buying 1.5 shares from player Y, at $12 per share (midway between your two prices), and not matching the order from player Z. Your order will remain at: buying 0.5 shares of athlete A at $13/share.

## Bank
As you can imagine, the above buying/selling only works when other players also want to buy/sell the same athlete, which can lead to a stagnant market. To provide liquidity, there also exists the Cowley Club Bank (or "the Bank") which has significant cash reserves and starts the game with large shares in all athletes. The bank will automatically buy or sell shares in an athlete at a few percentage points below/above the market value.

The exact formula for the price offered by the bank to sell (_Ps_) or buy (_Pb_) is based on the current athlete value _V_, and the number of shares to be traded _N_:

_Ps = V * N * 1.05^N_

_Pb = V * N * 0.97^N_


# Start of the season - the auction
At the start of the season, the bank holds all the shares and every player has $100 to spend. There is an auction where you can place bids for the athletes you want, which allows you to decide exactly how much you think they're worth. After the auction closes, all bids are processed from highest unit price to lowest price. Thereafter, you are free to trade shares with other players or the bank. 

## Examples of auction bids being settled
### Example 1
* The bank holds 5 shares of athlete X, and all players have 00
* Player A bids for 4 shares of athlete X @ /share
* Player B bids for 3 shares of athlete X @ /share
* Player C bids for 10 shares of athlete X @ /share

Player A offered the highest price so gets all 4 desired shares paying $3 per share. Player B gets the 1 remaining share for $2, and player C gets nothing.

### Example 2
* The bank holds 5 shares of athlete X, and all players have 00
* Player A bids for 40 shares of athlete X @ /share
* Player A also bids for 100 shares of athlete Y @ $1/share

The highest price bid is processed first, so player A gets 40 shares of athlete X, then with their remaining $20 gets 20 shares of athlete Y.

