## Parser SQL

### Explicación del Proceso de Implementación

El parser SQL se implmenta en la clase database, la cual utiliza un método simple de tokenizacion (separar por espacios), los token obtenidos se cargan a un queue que permite extraer uno a uno los tokens y utilizar los pertinentes, de acuerdo a la operación requerida. No obstante, la implementación propuesta ignora por completo las keywords que no son necesarias para la acción, lo que podría conllevar a aceptar queries que no siguen la sintaxiss correcta de SQL. A pesar de esto, recurrimos a esta forma por questiones de complejidad y tiempo.

```cpp
    // Obtener nombre de la tabla
    std::string table_name = tokens.front();

    tokens.pop();
    tokens.pop();  // Remove FROM
    tokens.pop();  // Remove FILE

    // Obtener path del archivo
    std::string file_path = tokens.front();

    tokens.pop();
    tokens.pop();  // Remove USING
    tokens.pop();  // Remove INDEX

    // Obtener tipo de tabla
    std::string table_type = tokens.front();
    tokens.pop();

    // Crear tabla
    Table::mode type;
    Table* tNEW;
    if (table_type == "ISAM") {
        type = Table::mode::isam;
        tNEW = new Table(type, table_name);
    } else {
        return "Invalid table type";
    }
```