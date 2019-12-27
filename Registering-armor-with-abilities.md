Powered armor set gives you special ability whilst the player is wearing full armor set.

You can create your own armor sets.

# Armor description
At first you need to describe what player should wear to gain abilities. DivineRPG supplies _**IArmorSet**_ interface

     /**
     * Adds variant of armor set. Null-items is ignored
     */
    IArmorSet withVariant(Item helmet, Item chest, Item legs, Item boots, Item shield);

    /**
     * Adds variants of armor set. Null-items is ignored
     */
    IArmorSet withVariants(Item[] helmet, Item[] chest, Item[] legs, Item[] boots, Item[] shields);

    /**
     * Is current set applied on player
     *
     * @param entity - player
     */
    boolean isEquipped(PlayerEntity entity);


It allows to customise armor set description, for example:

* using any of possible helmets (pass an array with helmets to second method)
* using partial armor set (pass null to any armor piece to ignore it)

# Equipped handler
After creating armor set description you can add _**IEquipped**_ handler called after wearing/taking off described armor set.

    /**
     * Called when need to toggle powered armor ability
     *
     * @param player     - Player
     * @param isEquipped - is player full armored
     */
    void onEquppedChanged(PlayerEntity player, boolean isEquipped);

DivineAPI guarantees this call will be executed on _both sides_ and called once when player was equipped armor and when take it off.
Examples and tricks:
* Flying ability should disable once when player took off armor
* Speed up armor works with entity attributes and should disable speed increase after take off
* Auto step is meaningless on serverside so it should executing on _client_ side

# Power abilities
**_Power Abililties_** is the way to handle Forge events. For example, handling **LivingHurtEvent** can disable some types of damage for player.

There are some predefined armor abilities. All of them are found at **_divinerpg.api.armor.ArmorEvents.java_**.

Examples: 

     /**
     * Adding melee damage from player on server side
     *
     * @param e                    - event
     * @param damageConversionFunc - function modifying original damage amount
     */
     public static void onAddMeleeDamage(LivingHurtEvent e, Function<Float, Float> damageConversionFunc)

     /**
     * refilling hunger of player on server side
     *
     * @param e - tick event
     */
    public static void refillHunger(TickEvent.PlayerTickEvent e)

## IPowerAbility
For handling events use `IPowerAbility<T extends Event>`

     /**
     * Called on event when player is fully equipped.
     *
     * @param event - Forge event
     */
    void handleAbility(T event);

# IPoweredArmorSet

Interface containing all information about powered armor set.

Use `<T extends Event> IPoweredArmorSet addAbility(Class<T> clazz, IPowerAbility<T> ability)` method to create custom ability.

# Registry
All power sets need register.

Subscribe on registry event `RegistryEvent.Register<IPoweredArmorSet> e`. Than use interface implementations: **PoweredArmorSet** and **ArmorSet**. Additionally **PoweredArmorSet** extends ForgeRegistry object so don't forget to set registry name!

# Detecting "Is-Wearing" status
Every player tick Divine is checking wherever player armor inventory is changed. When actual changes are detected Divine posting own **IsEquippedEvent** event:

    private final IPoweredArmorSet armorSet;
    private boolean isEquipped = false;

    public IsEquippedEvent(PlayerEntity player, IPoweredArmorSet armorSet) {
        super(player);
        this.armorSet = armorSet;
    }

    /**
     * Get current armor set description
     */
    public IPoweredArmorSet getArmorSet() {
        return armorSet;
    }

    /**
     * Is current set equipped on player
     */
    public boolean isEquipped() {
        return isEquipped;
    }

    /**
     * Call method when player is equipped in current Armor set
     */
    public void confirmEquipment() {
        isEquipped = true;
    }

By default Divine checks each one of armor piece. If player contains all described armor pieces + shield event should be confirmed and _**IEquipped**_ handler is called

So for custom wearing status subscribe on _**IsEquippedEvent**_