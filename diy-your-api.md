## 说明
因为作者服务号权限问题，大部分高级API并未能完全实现，如果你需要，可以调用如下方法处理：
```ruby
# 暴露出：http_get,http_post两个方法，方便第三方开发者扩展未开发的微信API。
def http_get(url, headers={}, endpoint="plain")
  headers = headers.merge(access_token_param)
  WeixinAuthorize.http_get_without_token(url, headers, endpoint)
end

def http_post(url, payload={}, headers={}, endpoint="plain")
  headers = access_token_param.merge(headers)
  WeixinAuthorize.http_post_without_token(url, payload, headers, endpoint)
end
```

## 调用
```ruby
 $client.http_post(api_url, payload, headers, endpoint)
 $client.http_get(api_url, headers, endpoint)
```
在这里 **endpoint** 参数的作用在于选择使用微信何种API类型， 详见 https://github.com/lanrion/weixin_authorize/blob/master/lib/weixin_authorize.rb#L55

如果有任何反馈，请直接提issue.


