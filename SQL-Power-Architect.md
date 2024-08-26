# Käsitemalli

![image](https://github.com/user-attachments/assets/db9aeab4-392f-40af-b09d-6601f436d98a)

SQL Power Architectilla saa helposti luotua tietokantaan vietävät taulut tietoineen ja tehtyä taulujen yhdistelyt.

## Palikkaohjeet :

Kun avaat Power Architecin, näkyvissä on vain PlayPen Database vasemman laidan valikkopuussa. Älä hämäänny! 

Luo taulu joko klikkaamalla oikean laidan valikosta `Add Table`-kuvaketta tai ihan vain painamalla näppäintä `t`. 
Hiiren kursori on nyt iso plussa. Klikkaa keskellä olevaan valkoiseen tilaan, ja kas näin, taulu on valmis nimettäväksi. *Logical name*ssa voit käyttää ääkkösiä, *Physical name*ssa älä.

![image](https://github.com/user-attachments/assets/0ec71151-a7ff-420d-8cfc-d51e87d1c5a8)


Luo rivit tauluun joko klikkaamalla oikean laidan valikosta `Add Column`-kuvaketta tai painamalla näppäintä `c`.

![image](https://github.com/user-attachments/assets/e2add811-97d2-4a23-9697-799e1411bcaa)

Nimeä ja valitse tietotyyppi. Muista varcharissa laittaa ruksi kohtaan *Precision* ja kirjoittaa tarkoituksen mukainen merkkimäärä nollan tilalle.
Tarvittaessa ruksita kohta *In Primary Key*. *Allow Nulls*-kohdassa oletuksen on No, mutta jos haluat että tiedon voi jättää kirjaamatta, klikkaa ruksi ruutuun ja valitse alasvetovalikosta *Yes*.
