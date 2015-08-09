We are releasing a Bitcoin hardware wallet, [The Digital Bitbox (DBB)](https://digitalbitbox.com), starting mid-October '15. It is a minimalistic, sturdy and portable device designed for use with a laptop.

We have paid careful attention to fund security and towards opening up the device to a broad range of applications. Special features are:

1. The DBB has a dedicated SD card slot for backup and restoration of keys. Other hardware wallets do not provide a secure way to [backup and restore keys](http://support.ledgerwallet.com/knowledge_base/topics/the-seed-is-generated-at-initialization-time-on-the-computer-isnt-that-insecure).

2. Current hardware [wallet](https://www.ledgerwallet.com) [companies](https://www.bitcointrezor.com) build their own [Chrome apps](https://www.youtube.com/watch?v=PFvHq8zEgd8) or clients to interface with their hardware wallets. 

    On the other hand, we are building a generic API that can be used to access the hardware wallet functionality over HTTP.

    This enables any wallet to easily interface with the DBB. Other app such as [Blockchain Identity](https://onename.com), [shared replicated ledgers](https://erisindustries.com) can also leverage our wallet as a signing device.