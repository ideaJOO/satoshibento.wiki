# SatoshiBento
<a href="https://satoshibento.io"><img height="80" src="https://github.com/ideaJOO/satoshibento/blob/main/resource/satoshibento-orangepill01.png"></a>

_SatoshiBento is a service that utilizes the bitcoin network._
***

## Core Services
### Notary service for your file
* The digest of the original file is stored in the bitcoin network.
* The original file and the associated certificate are stored together in the ipfs.
* Therefore whether it's through the satoshibento or not, you can check the digest of file in the bitcoin network and can download origin file int the ipfs. 
* It is similar to the NFT concept, but not NFT.
### Engraving service for your message
*  Your message can easily be engraved in the bitcoin network.
*  Therefore whether it's through the satoshibento or not, you can read your message in the bitcoin network
***
## Core Features / Keywords
### OrderID 
*  A OrderID is issued per a digest of file or message.
*  The OrderID issued is the same as a _Satoshibento-BTC-address_.
*  Bitcoin(Sats) is transferred from User-BTC-address to the OrderID(_Satoshibento-BTC-address_), causing transactions.
*  In other words, identity verification anonymized by the OrderID is possible later. 
### Digest 
*  Every Order(_File, Message_) has its own Digest value. 
*  The Digest causes a unique OrderID to be issued.
*  The Digest can check for integrity of a Order(_File, Message_) on the satoshibento
*  In addition, the Digest of Order(_File_) is stored in bitcoin network.
### Receipt 
*  OrderDetails are written on a receipt.
*  You can download from ipfs and keep the receipt .
### Search 
*  You can get OrderDetail by searching for a OrderID on the satoshibento
### OP_RETURN for Message
*  A user's message of Order(_Message_) is engraved in bitcoin network. 
### OP_RETURN for SatoshiBentoIntegrity 
*  A Digest of Order(_File_) is stored in bitcoin network.
*  StringFormat is "_SatBtI {Digest of Order(File)} {OrderID[0:7]}_" 
*  StringSize is 79Byte. _(= 6+1+64+1+7)_
### OP_RETURN for SatoshiBentoReceipt
*  A ipfs-cid of Receipt of Order is stored in bitcoin network.
*  StringFormat is "_SatBtRecpt {ipfs-cid of Receipt of Order} {OrderID[0:7]}_" 
*  StringSize is 65Byte. _(= 10+1+46+1+7)_
***
## Design
<img height="300" src="https://github.com/ideaJOO/satoshibento/blob/main/resource/satoshibento-design.png">

### SatoshiBento-Shop
* https://satoshibento.io 
* Repository(Public) : https://github.com/ideajoo/satoshibento-shop (Vue)

### SatoshiBento-Receipt
* Core
* Repository(Private) : https://github.com/ideajoo/satoshibento-receipt (Golang)
* Dependency(Public) : https://github.com/ideajoo/go-bitcoin-opreturn (Golang)
* Dependency(Public) : https://github.com/ideajoo/go-bitcoin-cli-light (Golang)

### SatoshiBento-Clerk
* admin-api
* Repository(Private) : https://github.com/ideajoo/satoshibento-clerk (node.js)

***
## OrderCycle
<img height="300" src="https://github.com/ideaJOO/satoshibento/blob/main/resource/satoshibento-ordercycle.png">

### Status - Pending 
*  The Order started
*  This means that the satoshibento not yet received more than the minimum price of BTC(Sats) from the user.
### Status - InProgress
*  The notary service or the engraving service started
*  This means that the satoshibento received more than the minimum price of BTC(Sats) from the user.
### Status - Complete
*  The notary service or the engraving service completed
### Status - Expired 
*  The Order has expired after a certain period of time while pending
*  If there is even one deposit transaction in the OrderID, the Order does not expire.
### SubmitOrder -> Pending 
<img height="300" src="https://github.com/ideaJOO/satoshibento/blob/main/resource/satoshibento-ordercycle-pending.png">

### Pending -> InProgress
<img height="300" src="https://github.com/ideaJOO/satoshibento/blob/main/resource/satoshibento-ordercycle-inprogress.png">

### InProgress -> Complete
<img height="300" src="https://github.com/ideaJOO/satoshibento/blob/main/resource/satoshibento-ordercycle-complete.png">

### Pending -> Expired
<img height="300" src="https://github.com/ideaJOO/satoshibento/blob/main/resource/satoshibento-ordercycle-expired.png">


***
## Contact 
* Email: nerd@satoshibento.io
* Github(issue) : https://github.com/ideajoo/satoshibento/issues


