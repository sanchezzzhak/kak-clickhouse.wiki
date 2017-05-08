Документация на русском

**Как выполнить тесты** <br>
Настройка для phpstorm 2017

нужно поставить codecept глобально веррсию 2.2.*
```
composer global require "codeception/codeception=2.2.*" "codeception/specify=*" "codeception/verify=*"
```
если у вас установлены более ранее версии < `2.2.0` , то придется их снести 
```
composer global remove codeception/codeception
```