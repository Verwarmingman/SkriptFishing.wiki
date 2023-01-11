# 4.1 Rod Prestiges
## 3.1.1 Open up config.yml
Navigate to the **/plugins/CustomFishing** folder and open the **config.yml** file. The following default configuration will be available:

<details>

```
...
Rod:
    Settings:
        Max-Level: 10
        Experience-Cap-Base: 100
        Experience-Cap-Increase-Per-Level: 0.1
        Unbreakable: true
        Prestige:
            Max-Prestige: 0
            Price: 10000000
            Price-Increase-Per-Prestige: 0.25
            Enchant-Procc-Chance-Boost: 0.05
            Fish-Orbs-Boost: 0.05
            Enchant-Price-Increase: 0.1
...
```

</details>

## 3.1.2 Prestige Settings
At max rod level and all max enchants, you can prestige your rod. Prestiging is a new kind of upgrade that gives the user higher enchant procc rates, larger fish but also increased enchant prices. Prestiging resets your rod's level and its enchants. So be careful!

For example:
<details>

```
        Prestige:
            Max-Prestige: 0 --> Set to your preferred max prestige
            Price: 10000000 --> The base price, it will increase with (prestige level * price increase per prestige) every prestige
            Price-Increase-Per-Prestige: 0.25
            Enchant-Procc-Chance-Boost: 0.05
            Fish-Orbs-Boost: 0.05
            Enchant-Price-Increase: 0.1
```

</details>