# start

```.rb
gem install sinatra
gem install thin
```

# 動作確認
```.sh
ruby myapp.rb

# get
curl localhost:4567

# post
curl -d name=pollseed localhost:4567
```