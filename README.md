# problema-1
# [ID Cliente, Duración, Clics]
sesiones = [
    ["ID: 1235", 240, 10],
    ["ID: 2345", 45, 2],
    ["ID: 3456", 120, 5],
    ["ID: 5589", 300, 12],
    ["ID: 1234", 50, 7]]
def clasificar_compromiso(duracion, clics):

    if duracion > 180 and clics > 8:
        return "Alto"

    elif duracion < 60 or clics < 3:
        return "Bajo"

    else:
        return "Medio"
print("informe de compromiso\n")
for sesion in sesiones:
    id_cliente = sesion[0]
    duracion = sesion[1]
    clics = sesion[2]
    clasificacion = clasificar_compromiso(duracion, clics)
    print("Cliente:", id_cliente)
    print("Clasificación:", clasificacion)
