#CODIGO ACTUALIZADO DEL JUEGO#

import random

OPCIONES = ["piedra", "papel", "tijera"]
ATAJOS = {"1": "piedra", "2": "papel", "3": "tijera"}
# Cada clave le gana a su valor
GANA_A = {"piedra": "tijera", "papel": "piedra", "tijera": "papel"}


def pedir_jugada():
    """Devuelve la jugada del usuario, o None si quiere salir."""
    while True:
        entrada = input("\n1) piedra  2) papel  3) tijera  (s para salir): ").strip().lower()
        if entrada == "s":
            return None
        jugada = ATAJOS.get(entrada, entrada)
        if jugada in OPCIONES:
            return jugada
        print("Opción no válida, intenta de nuevo.")


def decidir_ganador(usuario, computadora):
    if usuario == computadora:
        return "empate"
    return "usuario" if GANA_A[usuario] == computadora else "computadora"


def jugar():
    marcador = {"usuario": 0, "computadora": 0, "empate": 0}
    print("=== PIEDRA, PAPEL O TIJERA ===")

    while True:
        usuario = pedir_jugada()
        if usuario is None:
            break

        computadora = random.choice(OPCIONES)
        print(f"Tú: {usuario} | Computadora: {computadora}")

        resultado = decidir_ganador(usuario, computadora)
        marcador[resultado] += 1
        mensajes = {
            "usuario": "¡Ganaste!",
            "computadora": "Perdiste.",
            "empate": "Empate.",
        }
        print(mensajes[resultado])
        print(
            f"Marcador -> Tú: {marcador['usuario']}  "
            f"Computadora: {marcador['computadora']}  "
            f"Empates: {marcador['empate']}"
        )

    print("\n¡Gracias por jugar!")


if __name__ == "__main__":
    jugar()


#ESTRUCTURA ACTUAL#

Inicio
Marcador en cero
Pedir jugada
¿Es "s"?
Sí
Despedida
Fin
No
¿Válida?
Sí
No
Computadora elige al azar
Decidir ganador
Empate, usuario o computadora
Actualizar y mostrar marcador







    
