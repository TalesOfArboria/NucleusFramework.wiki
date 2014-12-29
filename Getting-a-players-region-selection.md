Getting a players region selection with Nucleus is easy. Simply use the following code:

    import com.jcwhatever.nucleus.regions.selection.RegionSelection;
    import com.jcwhatever.nucleus.regions.selection.IRegionSelection;

    --------

    IRegionSelection selection = RegionSelection.get(player);
    if (selection != null) {
        Location p1 = selection.getP1();
        Location p2 = selection.getP2();
    }

Nucleus has it's own built in region selection provider that works the same as WorldEdit's region selection tool. However, if WorldEdit is installed on the server, Nucleus will use WorldEdit as the selection provider.

The server operator can also install a custom provider. Using the above code ensures you are using the server operators preferred region selection tool.