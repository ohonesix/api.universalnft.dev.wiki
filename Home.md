# UniversalNFT.dev documentation

This repository contains the code that powers the automatic XRPL image NFT metadata translation platform that you can use for free at [api.universalnft.dev](https://api.universalnft.dev) or [host your own](https://github.com/ohonesix/api.universalnft.dev/wiki/Self-Hosting).

<img width="832" alt="Screenshot-banner" src="https://github.com/ohonesix/api.universalnft.dev/assets/17687841/c1712460-8a7b-4a0f-be01-1aa407ec29be">


## What is it?

UniversalNFT.dev is a web platform that automatically translates pretty much _any_ XRPL XLS-20 image NFT into **one consistent** response format.

You no longer have to deal with _hundreds_ of different image NFT metadata schemas living on and off of the blochain.

Instead, metadata always comes back from api.universalnft.dev **exactly** like this

```
{
  "nfTokenID": "000803E8CEC1EB1B331D8A55E39D451DE8E13F59CF5509D5FA17E45000000527",
  "ownerAccount": "rPpMSFxzjqJ6AGgEZ8kgbQeeo6UJvUkVmb",
  "imageUrl": "https://cloudflare-ipfs.com/ipfs/bafybeiewsupnlepoyqp7rgghjhkkfubdv45pli26phogyeisu5t3siav44/1670271940652.png",
  "imageThumbnailCacheUrl": "https://api.universalnft.dev/v1.0/Image?file=000803E8CEC1EB1B331D8A55E39D451DE8E13F59CF5509D5FA17E45000000527.png",
  "timestamp": "2024-02-10T17:08:04.6653210Z"
}
```

UniversalNFT.dev connects directly to the XRPL and loads the NFT data from the blockchain, then it follows any needed hops to off-chain (usually IPFS) metadata and parses _that_ metadata file to find the actual NFT image URL (IFPS or anything else). You say "just give me the image url", we do that.


## Try it

Let's load the metadata for [this image NFT below](https://xpmarket.com/nfts/item/000803E8CEC1EB1B331D8A55E39D451DE8E13F59CF5509D5FA17E45000000527)

![Example NFT](https://cloudflare-ipfs.com/ipfs/bafybeiewsupnlepoyqp7rgghjhkkfubdv45pli26phogyeisu5t3siav44/1670271940652.png)

Go to [api.universalnft.dev](https://api.universalnft.dev) and perform the search by clicking "Try it out" 

<img width="1520" alt="image" src="https://github.com/ohonesix/api.universalnft.dev/assets/17687841/33fae945-385d-4bb4-b07f-e258f0f6e20e">

and then "Execute" without filling in any details, as this NFT is the default example on the web Swagger.

<img width="1520" alt="image" src="https://github.com/ohonesix/api.universalnft.dev/assets/17687841/3d415668-1622-44da-8d82-31e7c71b78a3">

Or, simply click the a prepopulated link such as https://api.universalnft.dev/v1.0/NFT?NFTokenID=000803E8CEC1EB1B331D8A55E39D451DE8E13F59CF5509D5FA17E45000000527&OwnerWalletAddress=rPpMSFxzjqJ6AGgEZ8kgbQeeo6UJvUkVmb

You should now receive the converted link to this image directly, as well as a resized thumbnail.

<img width="1488" alt="image" src="https://github.com/ohonesix/api.universalnft.dev/assets/17687841/15847b71-e2e5-4aed-87db-3107ded95bbf">


## Integration

You can use OpenAPI (Swagger) and Swagger Codegen to create a client in pretty much any programming language. See https://swagger.io/tools/swagger-codegen/ for details as there is already a lot of documentation available on how to do this.

You can also integrate manually using the REST API endpoints as shown in Swagger.

Our hosted OpenAPI spec can be found at https://api.universalnft.dev/swagger/v1/swagger.json


## Report a missing NFT metadata format

Please create a Github issue, or DM https://twitter.com/ohonesix with an example NFT and details.


## Limitations

The free infrastructure provided at [api.universalnft.dev](https://api.universalnft.dev) is meant for development and testing use only. If you want to use it in production it is highly recommended that you [host your own](https://github.com/ohonesix/api.universalnft.dev/wiki/Self-Hosting) by following the setup instructions as you will have much better performance.

The free hosted version has rate limits applied to incoming requests, as well as rate limits applied to outgoing XRPL cluster requests as to not overload the free XRPL cluster.

The free hosted version also has storage limits applied to the thumbnail image cache, so thumbnails will eventually be deleted automatically even if your application uses them. To recreate thumbnails you will have to call the /NFT endpoint again.

For maximum performance you should host your own Rippled node as well as your own UniversalNFT.dev server, then there are no limits!


## What about XLS-24d?

We would love for the XRPL to have a strict and well defined metadata format for all NFTs. We believe it would massively help with adoption of XRPL NFTs as it makes development much easier. This is the sole reason we created the project. However, since XLS-24d has not been accepted and been declared as the "right way" to do XRPL NFTs, we need something to tide us over. Also with any new standard, existing issued tokens will have to be reminted which many people are weary of. Universalnft.dev removes the need for remints, and gets us closer to one format to rule them all.

To help support the case for XLS-24d, you can request our converted output in the `art.v0` format by using the `/v1.0/NFT/art.v0` endpoint, and you will receive back a response like this

<img width="1536" alt="image" src="https://github.com/ohonesix/api.universalnft.dev/assets/17687841/07f7e9ee-056e-470a-afb0-c51acff2fb3f">


```
{
  "schema": "ipfs://QmNpi8rcXEkohca8iXu7zysKKSJYqCvBJn3xJwga8jXqWU",
  "nftType": "art.v0",
  "name": "000803E8CEC1EB1B331D8A55E39D451DE8E13F59CF5509D5FA17E45000000527",
  "description": "Converted with https://api.universalnft.dev at 2024-03-18T19:58:29.1105979Z",
  "image": "https://cloudflare-ipfs.com/ipfs/bafybeiewsupnlepoyqp7rgghjhkkfubdv45pli26phogyeisu5t3siav44/1670271940652.png"
}
```