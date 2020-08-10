# Onlinesim Ruby API

Wrapper for automatic reception of SMS-messages by onlinesim.ru

## Where apikey?

You need to create an account [HERE](https://onlinesim.ru/auth/register) and go to profile to get [APIKEY](https://onlinesim.ru/v2/pages/profile)

### Installation
You can install or upgrade package with:
```bash
$ gem install onlinesim
```
### Example
```ruby
require 'onlinesim'

# ...

driver = OnlineSim::Driver.new(:apikey => 'TOKEN').numbers
tzid = driver.get('vkcom')
puts driver.stateone(tzid)['number']
puts driver.close(tzid)
```

## Documentation

All documentation is in the wiki of this project - **[Documentation](https://github.com/s00d/onlinesim-ruby-api/wiki)**

## Bugs

If you have any problems, please create Issues here 
https://github.com/s00d/onlinesim-ruby-api/issues

## API

[GetUser API](https://github.com/s00d/onlinesim-ruby-api/wiki/GetUser) 

[GetNumbers API](https://github.com/s00d/onlinesim-ruby-api/wiki/GetNumbers) 

[GetRent API](https://github.com/s00d/onlinesim-ruby-api/wiki/GetRent) 

[GetProxy API](https://github.com/s00d/onlinesim-ruby-api/wiki/GetProxy) 

[GetForward API](https://github.com/s00d/onlinesim-ruby-api/wiki/GetForward) 

[GetFree API](https://github.com/s00d/onlinesim-ruby-api/wiki/GetFree) 