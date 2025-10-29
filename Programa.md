Proceso Evaluar_Empleados
    Definir numero_empleados, i, ausencias Como Entero
    Definir nombre Como Cadena
    Definir puntualidad, cumplimiento, actitud, promedio Como Real
    Definir mejorPromedio Como Real
    Definir empleadoDelMes Como Cadena

    mejorPromedio <- 4.5
    empleadoDelMes <- ""

    Escribir "¿Cuántos empleados desea evaluar?"
    Leer numero_empleados

    Para i <- 1 Hasta numero_empleados Con Paso 1 Hacer
        Escribir ""
        Escribir "Evaluando al empleado ", i
        Escribir "Ingrese el nombre del empleado:"
        Leer nombre

        Repetir
            Limpiar Pantalla
            Escribir "La puntualidad se evalúa según los siguientes parametros"
            Escribir "0 a 2 llegadas tarde al mes    -> 5 Puntos"
            Escribir "3 a 4 llegadas tarde al mes    -> 4 Puntos"
            Escribir "5 a 6 llegadas tarde al mes    -> 3 Puntos"
            Escribir "7 o más llegadas tarde al mes  -> 2 Puntos"
            Escribir "Ingrese la calificación de puntualidad (1 a 5): "
            Leer puntualidad
            Si puntualidad < 1 o puntualidad > 5 Entonces 
            	Escribir "Valor inválido"
            FinSi
        Hasta Que puntualidad >= 1 Y puntualidad <= 5

        Repetir
            Limpiar Pantalla
            Escribir "¿El empleado cumple satisfactoriamente con las responsabilidades propias de su cargo y requeridas por la empresa?"
            Escribir "Ingrese la calificación de cumplimiento (1 a 5): "
            Leer cumplimiento
            Si cumplimiento < 1 o cumplimiento > 5 Entonces 
            	Escribir "Valor inválido"
            FinSi
        Hasta Que cumplimiento >= 1 Y cumplimiento <= 5

        Repetir
            Limpiar Pantalla
            Escribir "Califique en base a los siguientes parametros: "
            Escribir "-Colaboración (+1 punto): Comparte conocimiento y trabaja bien en equipo."
            Escribir "-Proactividad (+1 punto): Toma iniciativa y propone mejoras en favor al equipo"
            Escribir "-Comunicación positiva (+1 punto): Mantiene el respeto con sus colegas de trabajo"
            Escribir "-Adaptabilidad (+1 punto): Acepta feedback y maneja de forma correcta los cambios del equipo"
            Escribir "-Compromiso (+1 punto): Muestra interes genuino en su trabajo"                    
            Escribir "Ingrese la calificación de actitud (1 a 5): "
            Leer actitud
            Si actitud < 1 o actitud > 5 Entonces 
            	Escribir "Valor inválido"
            FinSi
        Hasta Que actitud >= 1 Y actitud <= 5

        Repetir 
            Limpiar Pantalla
            Escribir "¿Cuántas ausencias tuvo en el mes?: "
            Leer ausencias
            Si ausencias < 0 Entonces
                Imprimir "Valor inválido"
            FinSi
        Hasta que ausencias >= 0

            Si ausencias == 0 Entonces
                ausencias <- 5
            Sino 
                Si ausencias == 1 Entonces 
                    ausencias <- 4
                Sino 
                    Si ausencias == 2 Entonces 
                        ausencias <- 3
                    Sino 
                        Si ausencias == 3 Entonces 
                            ausencias <- 2
                        Sino 
                            Si ausencias >= 4 Entonces 
                                ausencias <- 1
                            FinSi
                        FinSi
                    FinSi
                FinSi
            FinSi

       
        promedio <- (puntualidad + cumplimiento + actitud + ausencias) / 4

        Limpiar Pantalla
        Escribir "Empleado evaluado: ", nombre
        Escribir "Puntualidad: ", puntualidad
        Escribir "Cumplimiento: ", cumplimiento
        Escribir "Actitud: ", actitud
        Escribir "Ausencias: ", ausencias
        Si promedio >= 4.5 Entonces
            Escribir "Estado: Excelente desempeño"
        Sino
            Si promedio >= 3.5 Entonces
                Escribir "Estado: Buen desempeño"
            Sino
                Si promedio >= 2.5 Entonces
                    Escribir "Estado: Debe mejorar"
                Sino
                    Escribir "Estado: No cumple estándares"
                FinSi
            FinSi
        FinSi
        
        Escribir "Promedio obtenido: ", promedio

        Si promedio > mejorPromedio Y ausencias == 5 Entonces
            mejorPromedio <- promedio
            empleadoDelMes <- nombre
        FinSi
    FinPara

    Escribir "__________________________________________"
    Escribir "presione cualquier tecla para continuar..."
    
    Esperar Tecla
    Limpiar Pantalla
    Escribir "-------------------------------------"
    Si empleadoDelMes <> "" Entonces
        Escribir "El empleado del mes es: ", empleadoDelMes
        Escribir "Con un promedio de: ", mejorPromedio
    Sino
        Escribir "Ningún empleado cumple los requisitos para empleado del mes."
    FinSi
    Escribir "-------------------------------------"
FinProceso