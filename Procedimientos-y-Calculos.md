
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
<img src="https://user-images.githubusercontent.com/81889464/185856134-10aab501-55e8-4e92-9531-769c59f0f97b.jpg"
 alt="drawing" width="900"/>

### Valores

$R_{1} = 10 Ω$ | $V_{1} = 5 V$ | $I_{1} = 0,5 A$ | $W_{1} = 2.5 W $ 

$R_{2} = 24 Ω$ | $V_{2} = 6 V$ | $I_{2} = 0,25 A$ | $W_{2} = 1,5 W $

$R_{3} = 50 Ω$ | $V_{3} = 2,5 V$ | $I_{3} = 0,05 A$ | $W_{3} = 0,125 W $ 

$R_{4} = 25 Ω$ | $V_{4} = 6,25 V$ | $I_{4} = 0,25 A$ | $W_{4} = 1,5625 W $

$R_{5} = 60 Ω$ | $V_{5} = 3,75 V$ | $I_{5} = 0,0625 A$ |  $W_{5} = 0,234375 W $

$R_{6} = 20 Ω$ | $V_{6} = 3,75 V$ | $I_{6} = 0,1875 A$ | $W_{6} = 0,703125 W $ 

$R_{7} = 20 Ω$ | $V_{7} = 4 V$ | $I_{7} = 0,2 A$ | $W_{7} = 0,8 W $

$R_{8} = 30 Ω$ | $V_{8} = 1,5 V$ | $I_{8} = 0,05 A$ | $W_{8} = 0,075 W $ 

$R_{eq} = 30 Ω$ | $V_{eq} = 15 V$ | $I_{eq} = 0,5 A$ |  $W_{t} = 7,5 W $



## Cálculo

Primero aplicamos reduccion de resistencias $R_{5}$ y $R_{6}$

$R_{56} = \frac{60Ω \cdot 20Ω}{60Ω + 20Ω}$

Luego de esto queda una resitencia en serie de $15Ω$ en serie con $R_{4}$ por lo cual las sumamos

$R_{456} = 40Ω$

$R_{38} = 80Ω$

Aplicamos reduccion de resistencias en $R_{7}$ Y $R_{8}$

$R_{78} = \frac{20Ω \cdot 80Ω}{20Ω + 80Ω} = \frac{1600}{100} = 16Ω$

Sumamos $R_{78}$ Y $R_{2}$ ya que se encuentran en serie

$R_{278} = 16Ω + 24Ω = 40Ω$

Aplicamos reduccion de resistencias entre las resistencias resultantes $R_{456}$ Y $R_{278}$

$R_{2456782} = \frac{40Ω \cdot 40Ω}{40Ω + 40Ω} = \frac{1600}{80} = 20Ω$

Las resistencias $R_{1}$ y la resistencia antes calculada se encuentran en serie, por lo que se suman

$R_{eq} = 10Ω + 20Ω = 30Ω$ 

Con el circuito ya simplificado hallamos la intensidad de $R_{eq}$

$I_{t} = \frac{15}{30} = 0,5A$

Con el principio de division de corriente encontramos la intensidad en el resto del circuito, ya que ya hallamos $I_{t}$ y por consecuente $I_{1}$

$I_{2378} = \frac{1}{2} \cdot \frac{40}{24+16+40}$

$I_{2378} = \frac{1}{4} = 0,25A$ 

Aplicamos de nuevo el principio de division de corriente para conocer el acorriente de $R_{3}$ y $R_{8}$
 
$I_{38} = \frac{1}{4} \cdot \frac{20}{50+30+20}$

$I_{38} = \frac{1}{20} = 0,05A$

Para hallar la corriente de $R_{456}$ es necesario aplicar division de corriente

$I_{456} = \frac{1}{2} \cdot \frac{40}{40}$

Debido a que $R_{4}$ y $R_{56}$ se encuentran en serie por lo cual tienen la misma corriente, ademas sabemos que $R_{5}$ y $R_{6}$ se encuentran en paralelo, por lo cual calculando $V_{56}$ podemos saber el voltaje de ambas resistencias

$V_{56} = 0,25 \cdot 15Ω = 3,75$

Ahora calculamos la intensidad de $R_{7}$ gracias a la ley de conservacion

$R_{7} = \frac{1}{4} - \frac{1}{20} = 0,2A$

Hallamos los valores faltantes por medio de la ley de Ohm.

$I_{5} =  \frac{3,75V}{60Ω} = 0,0625A$

$I_{6} = \frac{3,75V}{20Ω} = 0,1875A$

$V_{7} = 20Ω \cdot 0,2A = 4V$

$V_{1} = 10Ω \cdot 0,5A = 5V$

$V_{2} = 24Ω \cdot 0,25A = 6V$

$V_{3} = 50Ω \cdot 0,05A = 2.5V$

$V_{4} = 25Ω \cdot 0,25A = 6,25V$

Para finalizar hallamos las potancias de cada resistencia

$P_{1} = 5 \cdot 0,5 = 2,5W$

$P_{2} = 6 \cdot 0,25 = 1,5W$

$P_{3} = 2,5 \cdot 0,05 = 0,125W$

$P_{4} = 6,25 \cdot 0,25 = 1,5625W$

$P_{5} = 3,75 \cdot 0,0625 = 0,234375W$

$P_{6} = 3,75 \cdot 0,1875 = 0,703125W$

$P_{7} = 4 \cdot 0,2 = 0,8W$

$P_{8} = 1,5 \cdot 0,05 = 0,075W$

$P_{eq} = 15 \cdot 0,5 = 7,5W$

## Simulación

#### Medicion de voltaje en todos los elementos resistivos.

<img src="https://user-images.githubusercontent.com/81889464/185832203-85aae6eb-60b6-4618-9b42-7d83c4765934.jpg" alt="drawing" width="900" />

<img src="https://user-images.githubusercontent.com/81889464/185832220-1878bb36-2c38-492c-b01c-420c2cedf240.jpg" alt="drawing" height="700"/>

#### Medicion de corriente en todos los elementos resistivos.

<img src="https://user-images.githubusercontent.com/81889464/185832414-94088d0e-9baa-4679-8e90-ee0a999a4744.jpg" alt="drawing" width="900"/>

<img src="https://user-images.githubusercontent.com/81889464/185832421-538abf2e-ba59-40fb-98f8-894ece39e89f.jpg" alt="drawing" height="700"/>

<img src="https://user-images.githubusercontent.com/81889464/185832947-8c51d361-5327-4eab-bcb3-2e0252a48131.jpg" alt="drawing" width="900"/>



#### Medicion de la potencia absorbida por los elementos resistivos.

<img src="https://user-images.githubusercontent.com/81889464/185832834-867bcf73-766f-4e05-a619-487ab2dbca9d.jpg" alt="drawing" width="900"/>

#### Medicion de la potencia otorgada por la fuente de tension.

<img src="https://user-images.githubusercontent.com/81889464/185833041-c799ce17-9257-45a2-978c-1b63f4c3bbc2.jpg" alt="drawing" width="900"/>

![WhatsApp Image 2022-08-26 at 8 16 59 AM](https://user-images.githubusercontent.com/81889464/186912692-c0a09f3c-d349-4b3a-ae74-c623e0c5406a.jpeg)
![WhatsApp Image 2022-08-26 at 8 17 21 AM](https://user-images.githubusercontent.com/81889464/186912707-c10744b0-3d5e-4d83-b029-2b27fe462aae.jpeg)
![WhatsApp Image 2022-08-26 at 8 16 49 AM](https://user-images.githubusercontent.com/81889464/186912713-21aabe3d-c276-4efa-8960-f229ea4cc14c.jpeg)

![WhatsApp Image 2022-08-26 at 8 16 34 AM](https://user-images.githubusercontent.com/81889464/186912735-1768e6f9-1030-460f-bb1f-c093643ab9dd.jpeg)

![WhatsApp Image 2022-08-26 at 8 16 18 AM](https://user-images.githubusercontent.com/81889464/186912743-ab605026-2d50-488a-99da-a15d067edb84.jpeg)

![WhatsApp Image 2022-08-26 at 8 15 47 AM](https://user-images.githubusercontent.com/81889464/186912762-4d0af401-be8b-4f69-80f0-67b2901b84ae.jpeg)
![WhatsApp Image 2022-08-26 at 8 15 21 AM](https://user-images.githubusercontent.com/81889464/186912784-5c0d8ccd-a40f-4653-bf10-29bfcf89be5a.jpeg)
![WhatsApp Image 2022-08-26 at 8 15 02 AM](https://user-images.githubusercontent.com/81889464/186912807-6b228f6a-1990-4eb3-96ec-843f157d6527.jpeg)

![WhatsApp Image 2022-08-26 at 8 14 44 AM](https://user-images.githubusercontent.com/81889464/186912823-14ae4d1b-c280-4747-850b-e7b0db22ed84.jpeg)

