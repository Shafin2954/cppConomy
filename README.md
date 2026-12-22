# cppConomy

A command-line economy you can poke at. Farmers, labourers, firms and consumers trade in shared markets; change a wage, a tax or a farmer's technology, let a day pass, and watch prices and demand respond.

A group project in plain C++, with no libraries to install.

## Build and run

```bash
git clone https://github.com/Shafin2954/cppConomy.git
```

```bash
cd cppConomy
```

```bash
g++ -o cppConomy main.cpp
```

```bash
./cppConomy
```

## Try this first

Type these one at a time:

```
status
select_market(Rice)
market_details
select_farmer(Shafin)
farmer_supply(Rice, 60)
farmer_upgrade(0.9)
pass_day
```

You upgrade one farmer's technology, let a day pass, and see how supply and prices respond. Weather changes daily too, so results vary. `help` lists every command.

## What is modelled

- **Markets** find an equilibrium price from supply and demand curves
- **Consumers** have marginal utility, substitution and consumer surplus
- **Farmers** have supply curves that shift with weather, tax and technology
- **Firms** have production, costs, and labour versus capital efficiency

## Contributors

- Md Shafin Ahmed Soron
- Khandaker Rudaba Tasnia
- Kawshik Deb Nath
- Md Siam Mahmud
- Lamia Akter
