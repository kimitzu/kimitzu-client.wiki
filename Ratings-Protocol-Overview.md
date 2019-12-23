How does the ratings system work?  
 The current ratings system being used in OpenBazaar is not immutable--vendors can alter or delete bad ratings.  Kimitzu tackles this by maintaining a separate p2p network which maintains a list of broadcasted ratings.  See this page for more detail about the ratings protocol.   

 ## Broadcasting Ratings

 At any point in the transaction, a seller or buyer can broadcast a rating to the network with the following information attached

    Source:ID
    	- The source is the sender of the rating, this is denoted by the PeerID of the source.
    Target:ID
    	- The target is the recipient of the rating, this can be a PeerID or 
    		a specific listing ID.
    Rating Data:Object
    	- Rating Data contains the complete details regarding the rating. (comments, sum, etc)
    Order:ID
    	- The transaction related to the Rating.
    		There can only be one Rating per Source per Order ID.
    Signature:Object
    	- This is the mirrored signature fields from the Order.

 It's automatically assumed that the orders aren't considered as complete yet as such they're not immediately checked for validity. Since transactions have a specified lifespan, garbage ratings are automatically disposed of throughout the rating lifecycle.

 The ratings are then broadcasted throughout the network and any online remote peers are going to ingest the received broadcasting data.

 ## Finding Ratings

 In any event that the user needs the ratings of a specific ID, the local service sends out a `SEEK` broadcast to the network with an accompanying ID. Any online peers that has ratings stored in their database that's related to the SEEK'd ID sends the ratings to the seeker peer.

 The remote peers are going to run validations on the unvalidated ratings first to confirm if the order has been marked as complete before sending it to the requesting peer. Expired or uncompleted transactions gets discarded from the database.

 Sample Rating Seek

    	PeerA            PeerB            PeerC            PeerD
    	  |                |                |                |
    SEEK ID:AB12 ---OK-->|                |                |
        |          \-----------------OK-->|                |
        |           \---------------------------------OK-->|
        |                |                |                |
    OPEN RECVR           |                |                |
        |                |                |                |
        |<--OK--------------------- RESP RA:[...]          |
        |                |                |                |
        |<--OK------ RESP RA:EF56         |                |
        |<--OK--------------------------------------- RESP RA:[...]
        |                |                |                |
    CLOSE RECVR          |                |                |
        |                |                |                |
        |<--FAIL---- RESP RA:GH78         |                |
        |                |                |                |        
    	PeerA            PeerB            PeerC            PeerD

 In this case, `SEEK` opens some sort of a 'mailbox' (denoted as `RECV`) where the remote peers can send the data. The lifetime of `RECV` is configured on `SEEK`.

 ### Source Code

 The backend runs on the `satellite` module of https://[github.com/nokusukun/particles](http://github.com/nokusukun/particles)

 Though the code itself is rather well documented, the [READEME.md](http://reademe.md) of that github repo is rather outdated--please take whatever is in there with a grain of salt. 