# TRABAJO AUTONOMO 2
#PROGRAMA DE EL PROYECTO AUTONOMO




# A CONTINUACION EL CODIGO DE PYTHON DEL JUEGO 
import random

def obtener_eleccion_computadora():
    opciones = ["piedra", "papel", "tijera"]
    return random.choice(opciones)

def determinar_ganador(jugador, computadora):
    if jugador == computadora:
        return "empate"
    elif (
        (jugador == "piedra" and computadora == "tijera") or
        (jugador == "papel" and computadora == "piedra") or
        (jugador == "tijera" and computadora == "papel")
    ):
        return "jugador"
    else:
        return "computadora"

def jugar():
    print("========================================")
    print(" ¡Bienvenido a Piedra, Papel o Tijera!  ")
    print("========================================")
    
    puntos_jugador = 0
    puntos_computadora = 0
    opciones_validas = ["piedra", "papel", "tijera"]
    
    while True:
        # Pedir la jugada y convertirla a minúsculas
        jugador = input("\nElige piedra, papel o tijera (o escribe 'salir' para terminar): ").lower()
        
        if jugador == "salir":
            print("\n¡Gracias por jugar! Resultado final:")
            print(f"Tú: {puntos_jugador} | Computadora: {puntos_computadora}")
            break
            
        if jugador not in opciones_validas:
            print("Opción no válida. Por favor, elige entre piedra, papel o tijera.")
            continue
            
        computadora = obtener_eleccion_computadora()
        
        print(f"Tu elección: {jugador}")
        print(f"Elección de la computadora: {computadora}")
        
        resultado = determinar_ganador(jugador, computadora)
        
        if resultado == "empate":
            print("¡Es un empate!")
        elif resultado == "jugador":
            print("¡Has ganado esta ronda!")
            puntos_jugador += 1
        else:
            print("¡La computadora ha ganado esta ronda!")
            puntos_computadora += 1
            
        print(f"Marcador -> Tú: {puntos_jugador} | Computadora: {puntos_computadora}")

# Ejecutar el juego
if __name__ == "__main__":
    jugar()
