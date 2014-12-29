Nucleus has a simple economy built in for when no other provider is available. If Vault is installed and vault has detected an economy provider, then the vault provider is used. A custom provider can also be installed by the server operator.

The economy provider can be accessed using: 

    IEconomyProvider economy = Nucleus.getProviderManager().getEconomyProvider();

However, to make things easier, a static utility class is also provided. The following are examples:

    /*
     *  Global account static methods.
     */

    double balance = EconomyUtils.getBalance(player.getUniqueId());
    EconomyUtils.deposit(player.getUniqueId(), 10.0D);
    EconomyUtils.withdraw(player.getUniqueId(), 10.0D);

    /*
     *  Global account example.
     */

    IAccount account = EconomyUtils.getAccount(player.getUniqueId());
    balance = account.getBalance();
    account.deposit(10.0D);
    account.withdraw(10.0D);

    /*
     * Bank account code examples.
     */

    if (!EconomyUtils.hasBankSupport())
        return;

    IBank bank = EconomyUtils.getBank("bankName");
    double bankBalance = bank.getBalance();
    
    IAccount bankAccount = bank.getAccount(player.getUniqueId());
    double balance = bankAccount.getBalance();
    bankAccount.deposit(10.0D);
    bankAccount.withdraw(10.0D);

    bank.deleteAccount(player.getUniqueId());

    IAccount newBank = EconomyUtils.createBank("newBankName");
    IAccount newBankAccount = newBank.createAccount(player.getUniqueId());

    /*
     * Global account money transfer example.
     */

    EconomyUtils.transfer(fromPlayer.getUniqueId(), toPlayer.getUniqueId(), 10.0D);

    /*
     * Account money transfer example.
     */

    IAccount fromAccount = EconomyUtils.getAccount(fromPlayer.getUniqueId());

    IBank bank = EconomyUtils.getBank("bankName");
    IAccount toAccount = bank.getAccount(toPlayer.getUniqueId());

    EconomyUtils.transfer(fromAccount, toAccount, 10.0D);
    
 


    