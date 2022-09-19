In most organizations, not all apps/servers can directly communicate to the internet, it's mostly done via  Proxy.

Setting up a proxy and testing your application is a tedious task. Here our goal is to send  Firebase  Push  Notification behind the proxy.

We need to set up and initialize our  FirebaseOption with the proxy setting.

### Setup Http Proxy  with  username/password

````
                               HttpClientBuilder builder = HttpClientBuilder.create();
				builder.useSystemProperties();
				builder.setProxy(new HttpHost(proxyHost, proxyPort));				
				CredentialsProvider credentialsProvider = new BasicCredentialsProvider();
				credentialsProvider.setCredentials(new AuthScope(proxyHost, proxyPort),
				new UsernamePasswordCredentials(proxyUser, proxyPassword()));
				builder.setDefaultCredentialsProvider(credentialsProvider);
				builder.setProxyAuthenticationStrategy(ProxyAuthenticationStrategy.INSTANCE);				
				CloseableHttpClient httpClient = builder.build();
				ApacheHttpTransport mHttpTransport = new ApacheHttpTransport(httpClient);
````

###  Initialize  Firebase

````
                                HttpTransportFactory httpTransportFactory = () -> mHttpTransport ;
				GoogleCredentials cred = GoogleCredentials.fromStream(stream, httpTransportFactory);
				options = FirebaseOptions.builder().setCredentials(cred).setHttpTransport(httpTransport).build();
                                //Initialize app
                                FirebaseApp app = FirebaseApp.initializeApp(options);
			         //send  message
                                FirebaseMessaging.getInstance(app).send(message);;
````




