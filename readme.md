# TRABAJO AUTONOMO 2
#PROGRAMA DE EL PROYECTO AUTONOMO




# A CONTINUACION EL CODIGO DE PYTHON DEL JUEGO 


import random

# =====================================
# JUEGO: PIEDRA, PAPEL O TIJERA
# =====================================

# Variable para llevar el marcador
puntos_jugador = 0
puntos_computadora = 0

# Lista con las opciones del juego
opciones = ["piedra", "papel", "tijera"]

# Mensaje de bienvenida
print("===================================")
print("   BIENVENIDO A PIEDRA, PAPEL O TIJERA")
print("===================================")

# Bucle principal: permite jugar varias rondas
while True:

    print("\nElige una opción:")
    print("1. Piedra")
    print("2. Papel")
    print("3. Tijera")
    print("4. Salir")

    # Solicitar la opción del jugador
    jugador = input("\nIngresa tu opción: ").lower()

    # Condición para salir del juego
    if jugador == "4" or jugador == "salir":
        print("\n¡Gracias por jugar!")
        break

    # Verificar que la opción sea válida
    if jugador not in opciones:
        print("Opción no válida. Intenta nuevamente.")
        continue

    # La computadora selecciona una opción al azar
    computadora = random.choice(opciones)

    # Mostrar las elecciones
    print("\nTú elegiste:", jugador)
    print("La computadora eligió:", computadora)

    # =====================================
    # ESTRUCTURAS CONDICIONALES
    # =====================================

    # Comprobar quién gana la ronda
    if jugador == computadora:
        print("\n¡Es un empate!")

    elif (jugador == "piedra" and computadora == "tijera") or \
         (jugador == "papel" and computadora == "piedra") or \
         (jugador == "tijera" and computadora == "papel"):

        print("\n¡Felicidades! Ganaste esta ronda.")
        puntos_jugador += 1

    else:
        print("\nLa computadora ganó esta ronda.")
        puntos_computadora += 1

    # Mostrar el marcador actualizado
    print("\n---------- MARCADOR ----------")
    print("Tus puntos:", puntos_jugador)
    print("Puntos de la computadora:", puntos_computadora)
    print("------------------------------")

# =====================================
# RESULTADO FINAL
# =====================================

print("\n========== RESULTADO FINAL ==========")
print("Puntos del jugador:", puntos_jugador)
print("Puntos de la computadora:", puntos_computadora)

if puntos_jugador > puntos_computadora:
    print("¡FELICIDADES! Eres el ganador del juego.")

elif puntos_jugador < puntos_computadora:
    print("La computadora ganó el juego.")

else:
    print("¡El juego terminó en empate!")

print("=====================================")
