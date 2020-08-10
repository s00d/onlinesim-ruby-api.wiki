[[<< go back](https://github.com/s00d/onlinesim-ruby-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetFree.png "Workflow Diagram")

# Methods

```ruby
require 'onlinesim'
driver = OnlineSim::Driver.new(:apikey => 'TOKEN').free
```

# Example

```ruby
require 'onlinesim'
# ...
driver = OnlineSim::Driver.new(:apikey => 'TOKEN').free
countries = driver.countries()
numbers = driver.numbers(countries[0]['country'])
messages = driver.messages(numbers[0]['number'])
```

## countries [[docs ru](https://onlinesim.ru/docs/api/ru#getfreecountrylist)] [[docs en](https://onlinesim.ru/docs/api/en#getfreecountrylist)]

Get country list

***

## numbers [[docs ru](https://onlinesim.ru/docs/api/ru#getfreephonelist)] [[docs en](https://onlinesim.ru/docs/api/en#getfreephonelist)]

Get numbers list

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $country | 7             | country code |

***

## messages [[docs ru](https://onlinesim.ru/docs/api/ru#getfreephonelist)] [[docs en](https://onlinesim.ru/docs/api/en#getfreephonelist)]

Get messages

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $number | no             | phone number |
| $page| 1             | page number |