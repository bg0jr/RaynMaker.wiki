
# How to assure the depot using warrants based on DAX?

- Assume current price is 11.698 (1 point == 1 euro)
- Assume we accept remaining risk of 10%
  - that would be 1170 points
- That means: basis for warrant is 11698 - 1170 = 10528
- Go to: [GodmodTrader](http://www.godmode-trader.de/hebelzertifikate/suche?constraints={"underlyingId":[133962],"eusipa2":24}&search=dax)
  - enter "short"
  - enter "basisprice" (range)
  - enter sell date
- Lets select: WPKN = CC6KWJ
  - price: 4.84 euro
  - exchange ratio: 0.01 (100 warrants to assure Dax once)
- 4.84 euro * 100 = 484 Euro
- that means: 484/11698 * 100 = 4.14 % (of the depot value required)
- assume depot value of 50 000 euro
  - 4.14% of 50000 euro = 2070 euro to assure the depot 
  - 2070/4.84 = 428 warrants to assure the depot
- total risk: 10 % (remaining risk) + 4.14% (assurance) = 14.14% 

