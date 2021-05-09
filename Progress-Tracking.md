**Project:** Cardano IntelliJ IDEA Plugin (MVP) 

**GitHub:** https://github.com/bloxbean/intelliada.git 

***

**Date :** **09 May 2021**

### A. Account Management in IntelliJ  - :heavy_check_mark:
  1. Account Management UI :heavy_check_mark:
  2. Create a new account :heavy_check_mark:
  3. Import an existing account from mnemonic :heavy_check_mark:
  4. Get balance (ADA) for the accounts :heavy_check_mark:
  5. Copy Address / Mnemonic from menu :heavy_check_mark:

### B. Remote Node Configuration UI  - :heavy_check_mark:
  1. Configure Blockfrost Testnet / Mainnet Node :heavy_check_mark:

### C. Simple Payment Transaction Signing (https://github.com/bloxbean/cardano-client-lib.git ) :heavy_check_mark:
  1. CBOR serialization for simple payment transaction  :heavy_check_mark:
  2. JNI wrapper to invoke rust code from Java for transaction signing  :heavy_check_mark:

### Next:
- Simple ADA Simple Payment Transaction UI  - Not Started
- Simple ADA Simple Payment Transaction Integration with node - Not Started

**Screenshots**

![Account Management in IDE](https://gateway.pinata.cloud/ipfs/QmY1RM3ukKYBr5KFmkMwghKU5obEpHFtJCKoCkUeT1ZqiV)
[Account Management - HQ Image](https://gateway.pinata.cloud/ipfs/QmS1C4KFAZ3c81VZSmB2DFyLu5YtZW6oraYNd8EXKo9esd)

![Remote Node Configuration](https://gateway.pinata.cloud/ipfs/QmcsynhKB1wKPkyFUGWXEFveLzLnUAjeyQtR68qKiUduhD)
[Remote Node Config - HQ Image](https://gateway.pinata.cloud/ipfs/QmSJdV7jeqZCNbQaFsuRQk95ctNTSjLDSDnnn2jXNbFk8c)

***

**Date :** **25 Apr 2021**

### A. Address Generation Library in Java :heavy_check_mark:
  (https://github.com/bloxbean/cardano-client-lib.git - Uses Cardano Serialization Lib though JNI)
  1. Create New Address (Base/Ent Address & Mnemonic) - :heavy_check_mark:
  2. Derive Base Address from Mnemonic - :heavy_check_mark:
  3. CI Setup and v0.0.1 release for cardano-client-lib on Maven central - :heavy_check_mark: 

    (https://search.maven.org/artifact/com.bloxbean.cardano/cardano-client-lib)

  4. Integration in IntelliJ IDEA (Account Management UI) - **In Progress**

### B. Node Configuration - In Progress
  1. Cardano CLI Provider Configuration UI (Local Node) - :heavy_check_mark:
  2. Remote Node Configuration UI - **In Progress**


**Screenshots**

![Node Explorer UI in IDE](https://gateway.pinata.cloud/ipfs/QmQsbn3H7w7UsyAZ8mt5sSB46aoH1L1tSp6fg7uGLKQLfc)

![](https://gateway.pinata.cloud/ipfs/QmV7DbmPr7k88X68HeGft1qAWbddTSnJ72KribVq7idQVx)
[HQ Image](https://gateway.pinata.cloud/ipfs/QmQ4Zi4qFVNf7jfjsY4EGTr5iT3W5uz1sMbgYNhFPoNMwh)


***

### Next:
- Simple ADA Transfer UI  - Not Started
- Simple ADA Transfer Integration with node - Not Started




