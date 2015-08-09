**An overview for the Digital Bitbox (DBB)**

DBB is a Bitcoin hardware wallet designed to work in concert with the [Copay multi-signature mobile wallet](https://copay.io/) and the [Electrum desktop wallet](https://electrum.org/#home).

More integration and use-cases will be added after v1 release. We will ship v1 starting mid-October 2015.

**What's special about the DBB?**

1. It's minimalist, sturdy and portable: It fits key-rings much better than other hardware wallets.

2. It handles backup of keys much better: Current hardware wallets require users to use a secure computer to generate, back up and recover keys. An example, is [the Ledger Nano](https://ledger.groovehq.com/knowledge_base/topics/why-do-i-have-to-initialize-the-wallet-cant-i-use-it-immediately)

    DBB has an SD card slot which allows for secure backup and recovery. Generation of keys do not need a secure computer.

    This feature cannot be copied by Ledger or Trezor without fundamental changes to their architecture.

3. Web Wallet integration strategy is a game-changer: Users of the Ledger Nano need to use a [Ledger Chrome App](https://www.youtube.com/watch?v=PFvHq8zEgd8) to create transactions:

    The complete workflow can be conceived as: 

    Open hardware wallet app ---> Wallet fetches balance from Bitcoin network ---> Input payment address ---> Wallet creates transaction ---> Wallet communicates with hardware ----> Hardware signs and sends transaction to wallet ---> Wallet broadcasts to Bitcoin network.

    Ledger and Trezor own the complete workflow - both hardware and wallet app.

    *There are problems with this approach:*

    * Customers want greater wallet choice. One may prefer to use Darkwallet and another may prefer running a full node.

    - Suppose [Digital Asset](http://www.digitalasset.com/) creates a crypto-system for banks. Ledger would need to integrate new network functionality into the Ledger wallet. This can work for a small set of new applications, but the approach cannot scale smoothly to enable hundreds of use cases for hardware wallets.

    *Our solution*

    We have designed and are prototyping client side software with wallet functionality divorced from the "communication with hardware wallet" functionality.

    Any wallet can plug into an API and ask the hardware wallet to sign. A shared replicated ledger system can be easily integrated by accessing our API over an HTTP connection.

    This opens up our hardware to integration with Identity systems such as [OneName](https://onename.com), [shared replicated ledgers](https://erisindustries.com) etc. 

**Who is behind the product?**

The product is being developed by Douglas Bakkum, Jonas Schnelli and Sebastian Buergel.

[Douglas Bakkum](https://ch.linkedin.com/in/douglasbakkum) is a Neuroscientist. He has held doctorate and post-doctorate positions at Georgia Tech, University of Tokyo and (currently) ETH Zurich. He conceived and prototyped the hardware behind the product.

[Jonas Schnelli](https://github.com/jonasschnelli) is a Bitcoin core developer. Previously, he developed mobile and web applications for various Swiss institutions and created the ticketing app for the National train network. He conceived our wallet integration strategy.

[Sebastian Buergel](https://www.linkedin.com/in/sebastianbuergel) is pursuing a PHD in micro-machined devices for analysis of biological cells. Previously, he studied Bio-medical engineering at Caltech. He has a passion for Bitcoin, and will focus on integrating our hardware with other applications.

Additionally, Meher Roy focuses on Customer Development.

[Meher Roy](https://ch.linkedin.com/pub/43/969/254) works as a Strategic planner at GSK vaccines. He completed a Masters in Biochemical Engineering from IIT Delhi. He worked as an Adviser to [Hyperledger](http://hyperledger.com/) from concept phase to acquisition by [Digital Asset Holdings](http://www.digitalasset.com/).

**What is our longer-term vision?**

Pillars of our longer-term vision are:

1. Hardware wallets are *NOT* hardware wallets: They are secure key storage and signing devices. If one pairs them with an identity solution like OneName on Namecoin, they will be used for user identification. They can be used as password managers as well.

    We designed our web wallet integration strategy in order to facilitate these broad plays.

2. Future of key signing devices is integration into mobile: There will be mobiles with secure hardware elements acting as hardware wallet. We aspire to bring these to market.