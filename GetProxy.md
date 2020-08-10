[[<< go back](https://github.com/s00d/onlinesim-ruby-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetProxy.png "Workflow Diagram")

```ruby
require 'onlinesim'
driver = OnlineSim::Driver.new(:apikey => 'TOKEN').proxy
```

# Example

```ruby
require 'onlinesim'
# ...
driver = OnlineSim::Driver.new(:apikey => 'TOKEN').proxy
get = driver.get()
state = driver.state()
# or 
state = driver.stateone(tzid)
```

## get [[docs ru](https://onlinesim.ru/docs/api/ru#getproxy)] [[docs en](https://onlinesim.ru/docs/api/en#getproxy)]

Get new proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $class    | days            | days or traffic |
| $type     | private         | proxy type  for days |
| $connect  | https           | connection type for days |
| $count    | 1               | days count  |
| $operator | any             | operator code |
| $country  | 7               | country |
| $city     | any             | city |
| $port_count | 1             | port count for muliport |
| $session    | true          | session for traffic |

***

## state [[docs ru](https://onlinesim.ru/docs/api/ru#getstate35)] [[docs en](https://onlinesim.ru/docs/api/en#getstate35)]

Get proxy list

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $orderby   | no            | ASC or DESC |

***

## stateone [[docs ru](https://onlinesim.ru/docs/api/ru#getstate35)] [[docs en](https://onlinesim.ru/docs/api/en#getstate35)]

Get selected proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |

***

## changeip [[docs ru](https://onlinesim.ru/docs/api/ru#changeip)] [[docs en](https://onlinesim.ru/docs/api/en#changeip)]

Change proxy ip

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |

***

## changetype [[docs ru](https://onlinesim.ru/docs/api/ru#changetype)] [[docs en](https://onlinesim.ru/docs/api/en#changetype)]

Change proxy type

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |

***

## setcomment [[docs ru](https://onlinesim.ru/docs/api/ru#setcomment)] [[docs en](https://onlinesim.ru/docs/api/en#setcomment)]

Add comment to proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |
| $comment   | no            | comment for proxy^ empty string for delete |