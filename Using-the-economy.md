Nucleus has a simple economy built in for when no other provider is available. If Vault is installed and vault has detected an economy provider, then the vault provider is used. A custom provider can also be installed by the server operator.

The economy provider can be accessed using: 

    IEconomyProvider economy = Nucleus.getProviderManager().getEconomyProvider();

However, to make things easier, a static utility class is also provided. The following are examples:

    import com.jcwhatever.nucleus.utils.Economy;
    import com.jcwhatever.nucleus.providers.economy.IAccount;
    import com.jcwhatever.nucleus.providers.economy.IBank;

    --------

    /*
     *  Global account static methods.
     */

    double balance = Economy.getBalance(player.getUniqueId());
    Economy.deposit(player.getUniqueId(), 10.0D);
    Economy.withdraw(player.getUniqueId(), 10.0D);

    /*
     *  Global account example.
     */

    IAccount account = Economy.getAccount(player.getUniqueId());
    balance = account.getBalance();
    account.deposit(10.0D);
    account.withdraw(10.0D);

    /*
     * Bank account code examples.
     */

    if (!Economy.hasBankSupport())
        return;

    IBank bank = Economy.getBank("bankName");
    double bankBalance = bank.getBalance();
    
    IAccount bankAccount = bank.getAccount(player.getUniqueId());
    double balance = bankAccount.getBalance();
    bankAccount.deposit(10.0D);
    bankAccount.withdraw(10.0D);

    bank.deleteAccount(player.getUniqueId());

    IAccount newBank = Economy.createBank("newBankName");
    IAccount newBankAccount = newBank.createAccount(player.getUniqueId());

    /*
     * Global account money transfer example.
     */

    Economy.transfer(fromPlayer.getUniqueId(), toPlayer.getUniqueId(), 10.0D);

    /*
     * Account money transfer example.
     */

    IAccount fromAccount = Economy.getAccount(fromPlayer.getUniqueId());

    IBank bank = Economy.getBank("bankName");
    IAccount toAccount = bank.getAccount(toPlayer.getUniqueId());

    Economy.transfer(fromAccount, toAccount, 10.0D);
    
 
Note that due to incompatibilities with Vault's economy API and the Nucleus economy API, banks are not supported, even if the underlying economy supports it. If you need bank support, you can use the Nucleus economy or you may need to find/make an economy provider interface for your preferred plugin.