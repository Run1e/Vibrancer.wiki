If you want to try the code, you'll need to create a function called client_id which returns your [Imgur API OAuth2.0](https://api.imgur.com/oauth2/addclient) client id as such if you want to upload to imgur:

```autohotkey
client_id() {
	return "client_id_here"
}
```