# Numilogic: numismatics in logic programming

Numilogic is a framework for programming numismatics software in Prolog.  
I chose Prolog because it fits my needs for a database language with
simple syntax and strong semantics. 

## What the library consists of

I want to make a database of coins, then I want to use it in my other projects.
The database must not use any copyrighted materials, such as scans or photographies of coins.

First of all, the schema.  I want it to be a relational database, but defined in Prolog syntax.  There are currently the following relations defined in the system: 

* coin(CoinName, Denomination, Currency, Year, State)
* coin(CoinName, Denomination, Currency, Year, State, Type, Properties)
* cointype(TypeName, Properties)
* tran(Type, Market, Location, Timing, Assets, Commission).