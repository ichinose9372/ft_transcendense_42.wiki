Django RouterからHandler関数には、[HttpRequest](https://docs.djangoproject.com/en/5.0/ref/request-response/)が渡される。

SPAである必要があるので、routingはなし。最初に/getClientAppでclient appを全部投げる。