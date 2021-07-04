**Project:** Cardano IntelliJ IDEA Plugin (MVP) 

**GitHub:** https://github.com/bloxbean/intelliada.git 

**Expected release date of IntelliJ Plugin (1st Beta release):** 27th Jun 2021

***

**Date :** **4 July 2021**
- The first release is now available on IntelliJ Marketplace (https://plugins.jetbrains.com/plugin/17109-intelliada-cardano-integration) :heavy_check_mark:
- https://intelliada.bloxbean.com
- All features planned in MVP :heavy_check_mark:

**Date :** **20 Jun 2021**

### A. IntelliJ IDEA Plugin
  1. Toke Minting UI and service  :heavy_check_mark:
  2. Utxo explorer / selector  - :heavy_check_mark:
  3. Policy Script Management - :heavy_check_mark:
  4. Metadata Editor - :heavy_check_mark:
  5. Metadata Integration in Payment & Token Minting UI - :heavy_check_mark:

Next:
  1. Account details UI (Recent Transactions)  -  **In Progress**
  2. Bug fixes and preparation for Beta release - **Not Started**

***

**Date :** **06 Jun 2021**

### A. Cardano Client Java Library  - (https://github.com/bloxbean/cardano-client-lib.git)

  1. v0.1.0 release :heavy_check_mark:
  2. Blog posts  :heavy_check_mark:
  3. Bug fix release (v0.1.1) :heavy_check_mark:
  4. Enhancements (v0.1.2) - **In Progress**
      - Utxo selection strategy interface
      - Fingerprint calculation     
      - Bug fixes

### B. IntelliJ IDEA Plugin
  1. Integration with latest Cardano-client-lib  :heavy_check_mark:
  2. ADA Payment support (UI + service)  :heavy_check_mark:
  3. Native token transfer (UI + service) :heavy_check_mark:
  4. Utxo explorer / selector  - **In Progress**
  5. Token Minting Support - **Not started**
  6. Policy Script Management - **Not started**

***Screenshots***

Payment Transaction (Ada/Native Token)

![Payment Transaction](https://gateway.pinata.cloud/ipfs/QmcMvsF3ukYX1YxRcN6Kr5hDad9tsYifnV1RfDSxi5CkYs)

Utxo Selector

![Utxo Selector](https://gateway.pinata.cloud/ipfs/QmbKXZz4s8e9JQufm4rive92tUeuoFCPnZErNHExPwCdrh) 

***

**Date :** **23 May 2021**

### A. Cardano Client Java Library (v0.0.3)  - :heavy_check_mark: (https://github.com/bloxbean/cardano-client-lib.git)

  1. Integration with Blockfrost Node :heavy_check_mark:

         - Transaction Submission
         - Account details
         - Utxos ...

  2. Payment transaction (ADA/Native Token) integration with Blockfrost :heavy_check_mark:
  3. Token Mint transaction signing and submission  :heavy_check_mark:

         - APIs for ScriptHash and Policy ID generation

  4. Metadata support  :heavy_check_mark:

         - APIs to create Metadata according to CDDL spec
         - Helper to convert JSON (No schema) to metadata format.

### B. IDE Plugin changes 

  1. Simple ADA Payment Transaction UI  - **In progress**
  2. Token minting UI - **Not Started**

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

### C. Simple Payment Transaction Signing :heavy_check_mark: (https://github.com/bloxbean/cardano-client-lib.git)
  1. CBOR serialization for simple payment transaction  :heavy_check_mark:
  2. JNI wrapper to invoke rust code from Java for transaction signing  :heavy_check_mark:

### Next:
- Simple ADA Payment Transaction UI  - Not Started
- Simple ADA Payment Transaction Integration with node - Not Started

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




