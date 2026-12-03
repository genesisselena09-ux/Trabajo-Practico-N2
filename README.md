Algoritmo Temperaturas

    Definir i, criticas Como Entero
    Definir suma, maximo, temp, promedio Como Real

    suma <- 0
    maximo <- -1000
    criticas <- 0

    Para i <- 1 Hasta 24 Hacer
        Escribir "Ingrese la temperatura:"
        Leer temp

        suma <- suma + temp

        Si temp > maximo Entonces
            maximo <- temp
        FinSi

        Si temp > 35 Entonces
            criticas <- criticas + 1
        FinSi
    FinPara

    promedio <- suma / 24

    Escribir "Temperatura promedio: ", promedio
    Escribir "Temperatura maxima: ", maximo
    Escribir "Veces que supero los 35 grados: ", criticas
FinAlgoritmo






Algoritmo NotasCurso

    Definir N, i, aprobados Como Entero
    Definir nota1, nota2, nota3, promedio Como Real
    Definir sumaGeneral, promedioCurso Como Real

    Escribir "Ingrese la cantidad de alumnos:"
    Leer N

    sumaGeneral <- 0
    aprobados <- 0

    Para i <- 1 Hasta N Hacer
        Escribir "Ingrese las tres notas del alumno:"
        Leer nota1, nota2, nota3

        promedio <- (nota1 + nota2 + nota3) / 3
        sumaGeneral <- sumaGeneral + promedio

        Si promedio >= 6 Entonces
            Escribir "Aprobado"
            aprobados <- aprobados + 1
        SiNo
            Escribir "Desaprobado"
        FinSi
    FinPara

    Si N > 0 Entonces
        promedioCurso <- sumaGeneral / N
        Escribir "Promedio general del curso: ", promedioCurso
    SiNo
        Escribir "No hay alumnos"
    FinSi

    Escribir "Cantidad de aprobados: ", aprobados
FinAlgoritmo




Algoritmo InteresCompuesto

    Definir M, i Como Entero
    Definir C, capital, ganancia Como Real

    Escribir "Ingrese el capital inicial:"
    Leer C

    Escribir "Ingrese la cantidad de meses:"
    Leer M

    capital <- C

    Para i <- 1 Hasta M Hacer
        capital <- capital * 1.025
        Escribir "Saldo del mes ", i, ": $", capital
    FinPara

    ganancia <- capital - C

    Escribir "Ganancia total: $", ganancia
FinAlgoritmo

Algoritmo ControlVelocidad

    Definir N, i, excedidos Como Entero
    Definir suma, velocidad, maximo Como Real
    Definir promedio, porcentaje Como Real

    Escribir "Ingrese la cantidad de vehiculos:"
    Leer N

    suma <- 0
    excedidos <- 0
    maximo <- 0

    Para i <- 1 Hasta N Hacer
        Escribir "Ingrese la velocidad del vehiculo:"
        Leer velocidad

        suma <- suma + velocidad

        Si velocidad > maximo Entonces
            maximo <- velocidad
        FinSi

        Si velocidad > 120 Entonces
            excedidos <- excedidos + 1
        FinSi
    FinPara

    Si N > 0 Entonces
        promedio <- suma / N
        porcentaje <- excedidos * 100 / N

        Escribir "Porcentaje de vehiculos excedidos: ", porcentaje, "%"
        Escribir "Velocidad maxima: ", maximo, " km/h"
        Escribir "Promedio de velocidad: ", promedio, " km/h"
    SiNo
        Escribir "No se ingresaron vehiculos"
    FinSi
FinAlgoritmo





Algoritmo Factorial

    Definir N, i, factorial, divisores Como Entero

    Escribir "Ingrese un numero entero positivo:"
    Leer N

    factorial <- 1
    divisores <- 0

    Para i <- 1 Hasta N Hacer
        factorial <- factorial * i
    FinPara

    Para i <- 2 Hasta N - 1 Hacer
        Si N MOD i = 0 Entonces
            divisores <- divisores + 1
        FinSi
    FinPara

    Escribir "Factorial: ", factorial
    Escribir "Divisores sin contar el 1 y el mismo numero: ", divisores
FinAlgoritmo





Algoritmo CajaRegistradora

    Definir precio, subtotal, descuento Como Real
    Definir total, iva, totalFinal Como Real

    subtotal <- 0
    descuento <- 0

    Escribir "Ingrese el precio del producto (0 para terminar):"
    Leer precio

    Mientras precio <> 0 Hacer
        subtotal <- subtotal + precio

        Escribir "Ingrese el precio del producto (0 para terminar):"
        Leer precio
    FinMientras

    Si subtotal > 20000 Entonces
        descuento <- subtotal * 0.10
    FinSi

    total <- subtotal - descuento
    iva <- total * 0.21
    totalFinal <- total + iva

    Escribir "Subtotal: $", subtotal
    Escribir "Descuento: $", descuento
    Escribir "IVA: $", iva
    Escribir "Total a pagar: $", totalFinal
FinAlgoritmo





Algoritmo Combustible

    Definir T, L Como Real
    Definir atendidos Como Entero
    Definir finalizar Como Logico

    Escribir "Ingrese los litros disponibles:"
    Leer T

    atendidos <- 0
    finalizar <- Falso

    Mientras T > 0 Y finalizar = Falso Hacer
        Escribir "Cuantos litros solicita el vehiculo?"
        Leer L

        Si L <= T Y L > 0 Entonces
            T <- T - L
            atendidos <- atendidos + 1
            Escribir "Carga realizada"
        SiNo
            Escribir "Alerta: no hay suficiente combustible"
            finalizar <- Verdadero
        FinSi
    FinMientras

    Escribir "Vehiculos atendidos: ", atendidos
    Escribir "Litros restantes: ", T
FinAlgoritmo




Algoritmo Bacterias

    Definir X, M Como Real
    Definir horas Como Entero

    Escribir "Ingrese la cantidad inicial de bacterias:"
    Leer X

    Escribir "Ingrese la cantidad objetivo:"
    Leer M

    horas <- 0

    Mientras X < M Hacer
        X <- X * 3
        X <- X * 0.90
        horas <- horas + 3
    FinMientras

    Escribir "Poblacion final: ", X
    Escribir "Horas transcurridas: ", horas
FinAlgoritmo



Algoritmo Adivinanza

    Definir secreto, num, intentos Como Entero

    secreto <- 57
    intentos <- 0

    Repetir
        Escribir "Adivine el numero entre 1 y 100:"
        Leer num

        intentos <- intentos + 1

        Si num < secreto Entonces
            Escribir "El numero secreto es MAYOR"
        SiNo
            Si num > secreto Entonces
                Escribir "El numero secreto es MENOR"
            FinSi
        FinSi
    Hasta Que num = secreto

    Escribir "Adivinaste en ", intentos, " intentos"

    Si intentos <= 3 Entonces
        Escribir "Excelente"
    SiNo
        Si intentos <= 7 Entonces
            Escribir "Bueno"
        SiNo
            Escribir "Puede mejorar"
        FinSi
    FinSi
FinAlgoritmo



Algoritmo MayorYMenor

    Definir num, mayor, menor Como Entero

    Escribir "Ingrese un numero (-999 para terminar):"
    Leer num

    Si num <> -999 Entonces
        mayor <- num
        menor <- num

        Mientras num <> -999 Hacer
            Si num > mayor Entonces
                mayor <- num
            FinSi

            Si num < menor Entonces
                menor <- num
            FinSi

            Escribir "Ingrese otro numero (-999 para terminar):"
            Leer num
        FinMientras

        Escribir "Numero mayor: ", mayor
        Escribir "Numero menor: ", menor
    SiNo
        Escribir "No se ingresaron numeros"
    FinSi
FinAlgoritmo






Algoritmo ControlAcceso

    Definir claveCorrecta, clave, intentos Como Entero

    claveCorrecta <- 1234
    intentos <- 0

    Repetir
        Escribir "Ingrese la clave:"
        Leer clave

        intentos <- intentos + 1
    Hasta Que clave = claveCorrecta O intentos = 3

    Si clave = claveCorrecta Entonces
        Escribir "Acceso Concedido"
    SiNo
        Escribir "Tarjeta Bloqueada"
    FinSi
FinAlgoritmo




Algoritmo CajeroAutomatico

    Definir opcion Como Entero
    Definir saldo, monto Como Real

    saldo <- 50000

    Repetir
        Escribir "1. Consultar saldo"
        Escribir "2. Depositar dinero"
        Escribir "3. Extraer dinero"
        Escribir "4. Salir"
        Escribir "Elija una opcion:"
        Leer opcion

        Segun opcion Hacer
            1:
                Escribir "Saldo actual: $", saldo
            2:
                Escribir "Ingrese el monto a depositar:"
                Leer monto

                Si monto > 0 Entonces
                    saldo <- saldo + monto
                    Escribir "Deposito realizado"
                SiNo
                    Escribir "Monto no valido"
                FinSi
            3:
                Escribir "Ingrese el monto a extraer:"
                Leer monto

                Si monto > 0 Y monto <= saldo Entonces
                    saldo <- saldo - monto
                    Escribir "Extraccion realizada"
                SiNo
                    Escribir "Saldo insuficiente o monto no valido"
                FinSi
            4:
                Escribir "Gracias por utilizar el cajero"
            De Otro Modo:
                Escribir "Opcion incorrecta"
        FinSegun
    Hasta Que opcion = 4
FinAlgoritmo




Algoritmo DatosPostulante

    Definir edad, experiencia Como Entero
    Definir sueldo Como Real

    Repetir
        Escribir "Ingrese la edad (18 a 65):"
        Leer edad
    Hasta Que edad >= 18 Y edad <= 65

    Repetir
        Escribir "Ingrese los años de experiencia (0 a 40):"
        Leer experiencia
    Hasta Que experiencia >= 0 Y experiencia <= 40

    Repetir
        Escribir "Ingrese la pretension salarial:"
        Leer sueldo
    Hasta Que sueldo > 0

    Escribir "Ficha procesada con exito"
    Escribir "Edad: ", edad
    Escribir "Experiencia: ", experiencia, " años"
    Escribir "Pretension salarial: $", sueldo
FinAlgoritmo


