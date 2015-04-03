Nucleus has a simple economy built in for when no other provider is available. If Vault is installed and has detected an economy provider, then the Vault provider is used. A custom provider can also be installed by the server operator.

The economy provider can be accessed using: 

    IEconomyProvider economy = Nucleus.getProviderManager().getEconomyProvider();

However, to make things easier, a static convenience class is also provided. The following are examples:

    import com.jcwhatever.nucleus.providers.economy.Economy;
    import com.jcwhatever.nucleus.providers.economy.IAccount;
    import com.jcwhatever.nucleus.providers.economy.IBank;

    --------

    double balance = Economy.getBalance(player.getUniqueId());

    IAccount account = Economy.getAccount(player.getUniqueId());

    IEconomyTransaction transaction = Economy.createTransaction();
    transaction.deposit(account, 10.0D);

    transaction.commit()
        .onSuccess(new FutureSubscriber<IEconomyTransaction>() {
            @Override
            public void on(Result<IEconomyTransaction> result) {
                // it worked!
            }
        })
        .onError(new FutureSubscriber<IEconomyTransaction>() {
            @Override
            public void on(Result<IEconomyTransaction> result) {
                // oops!
            }
        });