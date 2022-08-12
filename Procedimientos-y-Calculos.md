
# Circuito 1 
![image](https://user-images.githubusercontent.com/81889464/183015833-a9a45ac2-f97c-4396-b149-7afdbef1cd72.png)

### Valores 
$R_{1} = 330 Ω$ | $V_{1} = 3,233 V$ | $I_{1} = 9,798 mA$ | $W_{1} = 31,678 mW $ 

$R_{2} = 1000 Ω$ | $V_{2} = 1,767 V$ | $I_{2} = 1,767 mA$ | $W_{2} = 31,215 mW $

$R_{3} = 220 Ω$ | $V_{3} = 1,767 V$ | $I_{3} = 8,031 mA$ | $W_{3} = 3,122 mW $ 

$R_{23} = 180,328 Ω$ | $V_{23} = 1,767 V$ | $I_{23} = 9,798 mA$ | $W_{23} = 17,32 mW $

$R_{t} = 510,328 Ω$ | $V_{t} = 5 V$ | $I_{t} = 9,798 mA$ |  $W_{t} = 48,988 mW $

## Cálculo 

Primero se extraen los datos relevantes del circuito como lo son las resistencias y el voltaje que es suministrado, luego de esto aplicamos la reducción de resistencias utilizando las que se encuentran en paralelo:

   $\frac{1}{R_{23}} = \frac{1}{R_{2}} + \frac{1}{R_{3}}$

   $\frac{1}{R_{23}} = \frac{1}{1000 Ω} + \frac{1}{220 Ω}$
   
   $\frac{1}{R_{23}} = \frac{61}{11000} Ω $
   
   $R_{23}=\frac{11000}{61} Ω$

   $R_{23} = 180,32787 Ω $

Debido a que al unir las dos resistencias en paralelo nos da como resultado un circuito con dos resistencias en serie, sumamos ambas para obtener la resistencia total:

   $R_{t} = R_{1} + R_{23}$

   $R_{t} = 330 Ω + 180,32787 Ω$

   $R-{t} = 510,32787 Ω$

Calculamos la intensidad total utilizando la ley de Ohm:

   $I_{t} = \frac{V_{t}}{R_{t}}$

   $I_{t} = \frac{5 V}{510,32787 Ω}$

   $I_{t} = 9,79762mA$

Debido a que la resistencia $R_{1}$ y el conjunto de resistencias $R_{23}$ se encuentran en serie, las intensidades para ambas son las mismas, despues de determinar esto, calculamos los voltajes de las resistencias cuyas intensidades ya conocemos:

   $V_{1} = I_{1} \cdot R_{1} $

   $V_{1} = 0,00979762 A \cdot 330Ω$

   $V_{1} = 3,23322V$
   
   $V_{23} = 0,00979762 A \cdot 180,32787Ω $

   $V_{23} = 1,76678V$

Al obtener el valor de el voltaje de la reduccion $V_{23}$, podemos aplicar este mismo voltaje a $V_{2}$ y a $V_{3}$ obteniendo estos voltajes podemos despejar las intensidades faltantes:

  $I=\frac{V}{R}$

  $I_{2}= \frac{1,76678V}{1000Ω}$

  $I_{2}= 0,00176678 A$

  $I_{3} = \frac{1,76678V}{220Ω}$
  
  $I_{3} = 0,00803082A$
  
Por ultimo hallamos la potencia absorbida:
  
  $P_{entrada} = 5V \cdot 9,797mA = 0,0489881 W$

  $P_{1} = 3,23V \cdot  9,797mA = 0,03167786 W$

  $P_{2} = 1,767V \cdot 1,767mA = 0,0031215115684W$

  $P_{3} = 1,767 \cdot 8,03mA = 0,0141886921596W $

## Simulación

#### Medicion de voltaje en todos los elementos resistivos.

<img src="https://user-images.githubusercontent.com/81889464/183339122-a22ccf8c-1aff-42d5-ab5d-f7507e35839b.png" alt="drawing" width="900"/>

#### Medicion de corriente en todos los elementos resistivos.

<img src="https://user-images.githubusercontent.com/81889464/183339441-4c59d8b3-d198-408a-b7a8-7e3e3595cdfe.jpg" alt="drawing" width="900"/>

#### Medicion de la potencia absorbida por los elementos resistivos.

<img src="https://user-images.githubusercontent.com/81889464/183501356-04ab63e1-f242-4dd9-acb3-f228ea7593aa.jpg" alt="drawing" width="900"/>

#### Medicion de la potencia otorgada por la fuente de tension.

<img src="https://user-images.githubusercontent.com/81889464/183501670-343bfa79-44f2-4c1b-8347-5880d772e3f9.jpg" alt="drawing" width="900"/>

## Componente practico

# Circuito 2

<img src="https://user-images.githubusercontent.com/81889464/184289683-2d822fc4-58f8-42df-8e62-0a7551fae6b5.png" alt="drawing" width="900"/>

### Valores

$R_{1} = 1000 Ω$ | $V_{1} = 0 V$ | $I_{1} = 0 uA$ | $W_{1} = 0 mA $ 

$R_{2} = 1000 Ω$ | $V_{2} = 0 V$ | $I_{2} = 0 uA$ | $W_{2} = 0 mA $

$R_{3} = 1000 Ω$ | $V_{3} = 0 V$ | $I_{3} = 0 uA$ | $W_{3} = 0 mA $ 

$R_{4} = 10000 Ω$ | $V_{4} = 0 V$ | $I_{4} = 0 uA$ | $W_{4} = 0 mA $

$R_{5} = 2200 Ω$ | $V_{5} = 0,416 V$ | $I_{5} = 189,266 uA$ |  $W_{5} = 78,734656 uW $

$R_{6} = 1000 Ω$ | $V_{6} = 0,189266 V$ | $I_{6} = 189,266 uA$ | $W_{6} = 35,82161 uW $ 

$R_{7} = 33000 Ω$ | $V_{7} = 4,205 V$ | $I_{7} = 127,427 uA$ | $W_{7} = 535,830535 uW $

$R_{8} = 68000 Ω$ | $V_{8} = 4,205 V$ | $I_{8} = 61,838 uA$ | $W_{8} = 260,02879 uW $ 

$R_{9} = 1000 Ω$ | $V_{9} = 0,189266 V$ | $I_{9} = 189,266 uA$ | $W_{9} =  35,82161 uW $

$R_{eq} = 26417,822 Ω$ | $V_{eq} = 5 V$ | $I_{eq} = 189,266 uA$ |  $W_{t} = 946,33 uW $



## Cálculo

Primero sumamos las resistencias que se encuentran en serie como lo son la resistencias $R_{14}$,  $R_{23}$ , $R_{56}$

$R_{14} = 11000$

$R_{23} = 2000$

$R_{56} = 3200$

Luego de esto aplicamos reduccion a las resistencias en paralelo.

$/frac{1}{R_{78}} = /frac{1}{33000} + /frac{1}{68000}  $

$/frac{1}{R_{78}} = /frac{101}{2244000} $

$R_{78} = /frac{2244000}{101} $

$R_{78} = 22217,82178 $

Luego debido a que la resistencia $R_{56}$ , la resistencia $R_{78}$ y $R_{9}$ estan en serie, se suman, esto nos da la resistencia equivalente.

$R_{eq} = 26417,8217  $

## Simulación

#### Medicion de voltaje en todos los elementos resistivos.

<img src="https://user-images.githubusercontent.com/81889464/184293729-578e5316-e103-432e-a1b0-676e0f54a37d.jpg" alt="drawing" width="900"/>

<img src="https://user-images.githubusercontent.com/81889464/184295118-6749eb2d-917d-453a-89e1-ea3c7ce384fa.jpg" alt="drawing" width="900"/>

#### Medicion de corriente en todos los elementos resistivos.

<img src="https://user-images.githubusercontent.com/81889464/184298253-e1233a2b-e1e8-45cb-9552-93131bfddebf.png" alt="drawing" width="900"/>

<img src="https://user-images.githubusercontent.com/81889464/184300741-680fc8c7-a0f3-4fd4-87b0-aefedf326dda.jpg" alt="drawing" width="900"/>

#### Medicion de la potencia absorbida por los elementos resistivos.

<img src="https://user-images.githubusercontent.com/81889464/184352871-63da0185-2472-4e47-9e14-54c47ecd6dc6.jpg" alt="drawing" width="900"/>

<img src="https://user-images.githubusercontent.com/81889464/184355652-3a0d6211-500a-4d0e-85e7-e5dce73955d9.jpg" alt="drawing" width="900"/>

#### Medicion de la potencia otorgada por la fuente de tension.

<img src="https://user-images.githubusercontent.com/81889464/184356960-218579e5-29a9-4e05-9f2e-c846793155ae.jpg" alt="drawing" width="900"/>




