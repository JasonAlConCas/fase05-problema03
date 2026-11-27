# Yeison Alexis Contreras Castañeda
# Grupo: 213022_1184
# Programa: Ingeniería Multimedia
# Curso: Fundamnetos de Programación 
def SolicitarEntero(Mensaje: str, Minimo: int = 0) -> int:
    while True:
        try:
            Valor = int(input(Mensaje))
            if Valor >= Minimo:
                return Valor
            else:
                print(f"Error: El valor debe ser mayor o igual a {Minimo}. Intente de nuevo.")
        except ValueError:
            print("Error: Debe ingresar un número entero válido.")
def CodigoExiste(MatrizInventario: list, Codigo: str) -> bool:
    for Articulo in MatrizInventario:
        if Articulo[0].upper() == Codigo.upper():
            return True
    return False
def RegistrarInventario() -> list:
    print("REGISTRO DE INVENTARIO")
    TotalArticulos = SolicitarEntero(
        "¿Cuántos artículos desea registrar? (Mínimo 5): ", 5)
    MatrizInventario = []
    for Indice in range(TotalArticulos):
        print(f"\nDatos del artículo #{Indice + 1}:")
        while True:
            Codigo = input("Código del artículo: ").strip()
            if not Codigo:
                print("Error: El código no puede estar vacío.")
            elif CodigoExiste(MatrizInventario, Codigo):
                print(f"Error: El código '{Codigo}' ya está registrado. Ingrese otro.")
            else:
                break
        Nombre = input("Nombre del artículo: ").strip()
        while not Nombre:
            Nombre = input(
                "Error: El nombre no puede estar vacío. Ingrese el nombre: "
            ).strip()
        StockActual = SolicitarEntero("Stock actual disponible: ", 0)
        StockMinimo = SolicitarEntero("Stock mínimo requerido: ", 0)
        Fila = [Codigo, Nombre, StockActual, StockMinimo]
        MatrizInventario.append(Fila)
    return MatrizInventario
def CalcularCantidad(StockActual: int, StockMinimo: int) -> int:
    if StockActual < StockMinimo:
        return StockMinimo - StockActual
    else:
        return 0
def MostrarReporte(MatrizInventario: list) -> None:
    print("\n" + "=" * 70)
    print("REPORTE DE REABASTECIMIENTO DE INVENTARIO")
    print("=" * 70)
    print(f"{'CÓDIGO':<12} | {'ARTÍCULO':<30} | {'CANTIDAD A PEDIR':>20}")
    print("-" * 70)
    for Articulo in MatrizInventario:
        Codigo = Articulo[0]
        Nombre = Articulo[1]
        StockActual = Articulo[2]
        StockMinimo = Articulo[3]
        CantidadPedir = CalcularCantidad(StockActual, StockMinimo)
        print(f"{Codigo:<12} | {Nombre:<30} | {CantidadPedir:>15} unid.")
    print("=" * 70)
def main():
    Inventario = RegistrarInventario()
    MostrarReporte(Inventario)
if __name__ == "__main__":
    main()
