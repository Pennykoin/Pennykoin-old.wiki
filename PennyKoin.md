Thank you for checking out PennyKoin!

This is the main development repository for the PennyKoin source code, which will allow you to build the pkdaemon node and pkwallet CLI software. 

The current build is known to compile on Ubuntu 16.04.5 LTS. Make sure the following packages are installed and run apt update && upgrade: 

     apt install screen make cmake build-essential libboost-all-dev pkg-config libssl-dev libzmq3-dev libunbound-dev libsodium-dev libminiupnpc-dev libreadline6-dev libldns-dev

Build by running 'make' in the git clone or unzip directory, and then you will find pkdaemon and pkwallet in ./build/releases/src. 

There is currently a problem (https://github.com/Pennykoin/Pennykoin/issues/4)  that prevents fresh nodes from downloading certain blocks; you will need to load the chaindata from the zip file linked in the issue on the main README. 

After loading the chaindata, run pkdaemon and allow to sync, then run 'pkwallet --help'. Use the following commands to create a new wallet or open an existing one. 

Wallet options:
  --wallet-file arg               Use wallet <arg>
  --generate-new-wallet arg       Generate new wallet and save it to <arg>
  --password arg                  Wallet password

Use these after you've opened your wallet: 

  address              Show current wallet public address
  balance              Show current wallet balance
  export_key           Show private key of the opened wallet
  incoming_transfers   Show incoming transfers
  list_transfers       Show all known transfers
  transfer             transfer <mixin_count> <addr_1> <amount_1> [<addr_2> <amount_2> ... <addr_N> <amount_N>] [-p payment_id] [-f fee] - Transfer <amount_1>,... <amount_N> to <address_1>,... <address_N>, respectively. <mixin_count> is the number of transactions yours is indistinguishable from (from 0 to maximum available)

Note that the only valid mixin currently is zero (0), and payment IDs are not yet implemented. 

Remember to increase the fee (-f) if transfer fails for being to big. 

