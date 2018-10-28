# Pre Requisites

Install Haskell toolkit: [Haskell Tool Kit](https://docs.haskellstack.org/en/stable/README/#how-to-install)

Follow the below instructions:

```
   curl -sSL https://get.haskellstack.org/ | sh
```

Create a new project: 

```
stack new my-project
cd my-project
stack setup
stack build
stack exec my-project-exe
```

To launch run : 
```
stack ghci
```

For a list of commands: 
```
stack
```
Clone the # Spedn 
```
$ git clone https://github.com/sriharikapu/Spedn.git 

or 

$ git clone https://bitbucket.org/o-studio/spedn.git
```
Build # Spedn
```
$ cd spedn/spedn
$ stack install
```
# Your first Smart contract
```
contract ExpiringTip(Ripemd160 alice, Ripemd160 bob) {

    challenge receive(Sig sig, PubKey pubKey) {
        verify hash160(pubKey) == bob;
        verify checkSig(sig, pubKey);
    }

    challenge revoke(Sig sig, PubKey pubKey) {
        verify checkSequence(7d);
        verify hash160(pubKey) == alice;
        verify checkSig(sig, pubKey);
    }
     challenge cancel(Sig Sig) {
        verify checkSequence(8b);
        verify checkSig(Sig, PubKey);
    }
}

```
Compile your smart contract:
```
$ spedn compile -c mycontract.spedn
```
Compiled contract template:
```
<alice> <bob> 2 PICK TRUE EQUAL IF 3 PICK HASH160 OVER EQUALVERIFY (...)
```



