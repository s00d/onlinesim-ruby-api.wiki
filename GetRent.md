[[<< go back](https://github.com/s00d/onlinesim-ruby-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetRent.png "Workflow Diagram")

```ruby
require 'onlinesim'
driver = OnlineSim::Driver.new(:apikey => 'TOKEN').rent
```

# Example


```ruby
require 'onlinesim'
# ...
driver = OnlineSim::Driver.new(:apikey => 'TOKEN').rent
tariffs = driver.tariffs()
get = driver.get()
state = driver.state()
# or 
state = driver.stateone(tzid)
close = driver.close(tzid)
```

## get [[docs ru](https://onlinesim.ru/docs/api/ru#getrentnum)] [[docs en](https://onlinesim.ru/docs/api/en#getrentnum)]

Get new rent number

| Params        | Default       | Description    |
| ------------- |:-------------:| :-------------:|
| $country      | 7             | country |
| $days         | 1             | count rent days |
| $extension   | false.         | auto extension |

***

## state [[docs ru](https://onlinesim.ru/docs/api/ru#getrentstate)] [[docs en](https://onlinesim.ru/docs/api/en#getrentstate)]

Get numbers list

***

## stateone [[docs ru](https://onlinesim.ru/docs/api/ru#getrentstate)] [[docs en](https://onlinesim.ru/docs/api/en#getrentstate)]

Get selected number

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | oreration tzid |

***

## extend [[docs ru](https://onlinesim.ru/docs/api/ru#extendrentstate)] [[docs en](https://onlinesim.ru/docs/api/en#extendrentstate)]

Extend user number

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |
| $days   | 1            | days count |

***

## portreload [[docs ru](https://onlinesim.ru/docs/api/ru#portreload)] [[docs en](https://onlinesim.ru/docs/api/en#portreload)]

Reload selected port

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |

***

## tariffs [[docs ru](https://onlinesim.ru/docs/api/ru#tariffsrent)] [[docs en](https://onlinesim.ru/docs/api/en#tariffsrent)]

Rent tariffs

***

## close [[docs ru](https://onlinesim.ru/docs/api/ru#closerentnum)] [[docs en](https://onlinesim.ru/docs/api/en#closerentnum)]

Close selected number

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |