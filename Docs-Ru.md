Документация на русском

**Как выполнить тесты** <br>
Настройка для phpstorm 2017

нужно поставить codecept глобально веррсию 2.2.*
```
composer global require "codeception/codeception=2.2.*" "codeception/specify=*" "codeception/verify=*"
```
если у вас установлены более ранние версии < 2.2.0 , то придется их снести
```
composer global remove codeception/codeception
```
Далее делаем все как в скриншоте
![](https://lh3.googleusercontent.com/iEffpUNcRXErCOqIdML_xYQ1LrjP3DbqocyxFQWDTZUAoTiFgAukWtkv_pLGe7VxG-eluAO1xe3UmoUdgSUtermBqdckXQ30ih7GSfMy0EX-BG-Fkms-EdEBA9YBA7v-xVWCvrvetVrTU4BnfHv4sZMpp9yisHyULXXOJ_znugkBQSeyYzN9iEEyCCvhlehY0ODtoiqQDQpVR30SahQ5kNuWTtxC5C5g1FBs530oHaeBtNe1LI_2xWLoLbWbz9wrbm5yjp7Jr3n13JqzPzD7noaHBohg3XyJfCneJAD42hpEEpFDBXy24SljU9pqSKdu_XIGcQUWk7F2TFJzsT0i01XRKzyacKYLJoSxFiG67h3ankCLbEjOlrJMuGVNf5zknvEzhb460IoUor4btUnwHgEnb_VPQGRPUaPGYpqcHfGiGDvsjqgm-KuLPNfnLgZfWaavxO4mOw9UZpRBeCoZh2_bBZN1-k0rvvoMbsTWwDCD8bXV0-UejsSlGylbiWdFZSjb5E9QXPrMinsbKcpCXoUorRn9bIiXEYDCnc6IZy1RVaJ5Q1aSYfGEnmT6-Och---nGVeY3bF-MBEgp8Swn1nv_mR4QucIbwl6hCmH5NPriQ=w1132-h615-no)