# What it does
Enabling end-to-end encryption will encrypt mod lists coming from clients, ensuring that outside sources cannot see or modify client's modlists.

This does NOT prevent clients from spoofing their modlists.

# How does it work specifically?

**Here is an image of how the joining process looks like:**

![explaination image](https://cdn.discordapp.com/attachments/983309905257697300/1117273857544425562/image.png)

*i did this in ms paint lol im not an artist*

## Initialization process

 - When enabled, the server will generate/re-generate/read your private and public RSA keys in your config files.

 - The client will also generate/re-generate/read their own AES keys by default for end-to-end encryption support. 

   - This can be turned off in the client's config, but they will lose access to servers with end-to-end encryption enabled.

## Request and response process

1. When a client joins, the server will send their RSA public key to the client along with their modlist request.

2. The client will then encrypt their modlist using their AES key, then encrypt their AES key with the public RSA key.

3. They will then send both encrypted modlist and AES key to the server as their response.

4. The server will then decrypt the AES key using their RSA private key, then decrypt the modlist using the AES key.

### Why use AES keys instead of encrypting the modlist using the RSA public key?

This is done to reduce the size of the RSA key, because you need a pretty big key to encrypt a pretty big modlist.
