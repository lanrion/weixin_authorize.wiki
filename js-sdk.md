此wiki基于master 分支，并且确保你的服务号有JS API的使用权限：

## 配置

### 如果需要支持多个公众号，目前只提供了redis存储方案，请添加如下配置：
```ruby
WeixinAuthorize.configure do |config|
  config.redis = redis
end
```

### 如果只是一个公众号，并且你的client为全局变量，无需做任何配置，直接存储在对象中，7200s后失效。

更多配置请查阅 [weixin_authorize 配置说明](https://github.com/lanrion/weixin_authorize/wiki/config)

## 基本使用方案：

Layout: 
```erb
<% sign_package = $weixin_client.get_jssign_package(request.url) %>
<%= javascript_include_tag 'weixin/jweixin-1.0.0' %>
<script>
  wx.config({
    debug: false,
    appId: "<%= sign_package['appId'] %>",
    timestamp: "<%= sign_package['timestamp'] %>",
    nonceStr: "<%= sign_package['nonceStr'] %>",
    signature: "<%= sign_package['signature'] %>",
    jsApiList: [
      'onMenuShareTimeline',
      'onMenuShareAppMessage',
      'onMenuShareQQ',
      'onMenuShareWeibo',
      'hideMenuItems',
      'showMenuItems',
      'hideAllNonBaseMenuItem',
      'showAllNonBaseMenuItem',
      'translateVoice',
      'startRecord',
      'stopRecord',
      'onRecordEnd',
      'playVoice',
      'pauseVoice',
      'stopVoice',
      'uploadVoice',
      'downloadVoice',
      'chooseImage',
      'previewImage',
      'uploadImage',
      'downloadImage',
      'getNetworkType',
      'openLocation',
      'getLocation',
      'hideOptionMenu',
      'showOptionMenu',
      'closeWindow',
      'scanQRCode',
      'chooseWXPay',
      'openProductSpecificView',
      'addCard',
      'chooseCard',
      'openCard'
    ]
  });


/*
 * 注意：
 * 1. 所有的JS接口只能在公众号绑定的域名下调用，公众号开发者需要先登录微信公众平台进入“公众号设置”的“功能设置”里填写“JS接口安全域名”。
 * 2. 如果发现在 Android 不能分享自定义内容，请到官网下载最新的包覆盖安装，Android 自定义分享接口需升级至 6.0.2.58 版本及以上。
 * 3. 完整 JS-SDK 文档地址：http://mp.weixin.qq.com/wiki/7/aaa137b55fb2e0456bf8dd9148dd613f.html
 */
  wx.ready(function () {
    // 5.2 图片预览
    $('img').click(function () {
      var img_src = $(this).prop("src");
      wx.previewImage({
        current: img_src,
        urls: [img_src]
      });
    });
  });
  wx.error(function (res) {
    // alert(res);
  });
</script>
<%= yield :weixin_api %>
```

需要通过js定制：
```erb
<%= content_for :weixin_api do %>
  <script type="text/javascript">
    wx.ready(function () {
      wx.onMenuShareAppMessage({
        title: "<%= @share_title %>",
        desc: "<%= @share_desc %>",
        link: "<%= @share_url %>",
        imgUrl: "<%= @share_img %>",
      });

      wx.onMenuShareTimeline({
        title: "<%= @share_title %>",
        link: "<%= @share_url %>",
        imgUrl: "<%= @share_img %>",
      });
    });
  </script>
<% end %>
```