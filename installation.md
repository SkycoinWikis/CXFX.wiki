![CXFX](../../Images/blob/master/headers/cxfx.png?raw=true)
[**HOME**](../../SkycoinProject/wiki) » [**CX**](../../CX/wiki) » [**CXFX**](./) » **INSTALLATION**

# Installation

1. Install patched cx (cxfx temporarly relies on unpublished cx modifications, this will be fixed in the future):

```shell
mkdir -p ~/go/src/github.com/skycoin/
cd ~/go/src/github.com/skycoin/
git clone https://github.com/asahi3g/cx/
cd cx
git checkout develop_cxfx
make build
```

2. Install cxfx :

```shell
mkdir -p ~/go/src/github.com/skycoin/
cd ~/go/src/github.com/skycoin/
git clone https://github.com/skycoin/cxfx
cd cxfx/tutorials
make 6_model
```

