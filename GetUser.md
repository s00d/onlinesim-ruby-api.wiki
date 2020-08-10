[[<< go back](https://github.com/s00d/onlinesim-ruby-api/wiki)] [[go next >>](https://github.com/s00d/onlinesim-ruby-api/wiki/GetNumbers)]

# Methods

```ruby
require 'onlinesim'
driver = OnlineSim::Driver.new(:apikey => 'TOKEN').user
```

# Example

```ruby
require 'onlinesim'
# ...
driver = OnlineSim::Driver.new(:apikey => 'TOKEN').user
balance = driver.balance()
```


## balance  [[docs ru](https://onlinesim.ru/docs/api/ru#getbalance)] [[docs en](https://onlinesim.ru/docs/api/en#getbalance)]

Get user balance and income

***

## profile

Get User profile
