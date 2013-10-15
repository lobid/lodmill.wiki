# Get index profiles for different endpoints

#### /resource

```curl -XGET 'http://quaoar1.hbz-nrw.de:9200/lobid-resources/_mapping?pretty=true' | grep '"http' | cut -d '"' -f2 | sort -u```

#### /organisation
```curl -XGET 'http://quaoar1.hbz-nrw.de:9200/lobid-organisations/_mapping?pretty=true' | grep '"http' | cut -d '"' -f2 | sort -u```

#### /item

```curl -XGET 'http://quaoar1.hbz-nrw.de:9200/lobid-items/_mapping?pretty=true' | grep '"http' | cut -d '"' -f2 | sort -u```

#### GND index
(Currently, there only exists a ```/person``` endpoint for part of GD data.)
```curl -XGET 'http://quaoar1.hbz-nrw.de:9200/gnd/_mapping?pretty=true' | grep '"http' | cut -d '"' -f2 | sort -u```

#### Get aliases

```curl -XGET 'http://quaoar1.hbz-nrw.de:9200/_alias/*'```