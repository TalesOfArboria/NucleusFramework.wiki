Nucleus does not provide its own permissions management. However it does have provider interfaces for permissions. The two included providers are for the basic Bukkit permission system and Vault. A server operator can also install a custom permissions provider.

The permissions provider can be accessed using the Permissions static convenience methods. The following are examples:

    import com.jcwhatever.nucleus.providers.permissions.Permissions
    import com.jcwhatever.nucleus.providers.permissions.IPermission

    --------

    /*
     * Dynamically registering a permission. 
     * (Using the plugin.yml recommended for non-dynamic permissions)
     */
    final IPermission parentPermission = 
              Permissions.register("permissionName", PermissionDefault.OP);
    
    /*
     * Register large amounts or unknown amounts of permissions
     * in a batch operation to improve performance.
     */
    Permissions.runBatchOperation(new Runnable() {
        @Override
        public void run() {
            for (int i=0; i < 1000; i++) {
                IPermission permission = 
                      Permissions.register("permission" + i, PermissionDefault.OP);
    
                permission.addParent(parentPermission, true);
            }
        }
    });

    /*
     *  Make sure the permission provider has group permission 
     *  support before using group permissions.
     */
    boolean hasGroupSupport = Permissions.hasGroupSupport();
    if (hasGroupSupport) {
        boolean hasGroupPermission = 
                      Permissions.hasGroup(player, "groupPermissionName");
    }
    else {
       boolean hasPermission = Permissions.has(player, "permissionName");
    }

Due to incompatibilities between Vaults API and the Nucleus API, world permissions support through Vault is not supported.


    