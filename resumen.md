# Lista de Matchers en Jest

## Matchers de Igualdad

```javascript
// Igualdad estricta (===)
expect(valor).toBe(5);
expect(valor).not.toBe(3);

// Igualdad de contenido (para objetos y arrays)
expect(objeto).toEqual({ nombre: 'Juan', edad: 25 });
expect(array).toEqual([1, 2, 3]);

// Estrictamente igual (verifica tipo y estructura)
expect(objeto).toStrictEqual({ nombre: 'Juan' });
```

## Matchers de Truthiness

```javascript
// Verdadero/Falso
expect(valor).toBeTruthy();      // cualquier valor "truthy"
expect(valor).toBeFalsy();       // null, undefined, false, 0, '', NaN

// Null y Undefined
expect(valor).toBeNull();        // exactamente null
expect(valor).toBeUndefined();   // exactamente undefined
expect(valor).toBeDefined();     // NO undefined

// Booleanos
expect(valor).toBe(true);
expect(valor).toBe(false);
```

## Matchers Numéricos

```javascript
// Comparaciones
expect(numero).toBeGreaterThan(3);           // mayor que
expect(numero).toBeGreaterThanOrEqual(3);    // mayor o igual
expect(numero).toBeLessThan(10);             // menor que
expect(numero).toBeLessThanOrEqual(10);      // menor o igual

// Igualdad (para decimales)
expect(0.1 + 0.2).toBeCloseTo(0.3);         // evita errores de punto flotante

// Tipos numéricos
expect(valor).toBeNaN();                     // es NaN
```

## Matchers de Strings

```javascript
// Contiene substring
expect(texto).toContain('hola');

// Expresión regular
expect(texto).toMatch(/patrón/);
expect(texto).toMatch('abc');

// Longitud
expect(texto).toHaveLength(5);
```

## Matchers de Arrays

```javascript
// Contiene elemento
expect(array).toContain('manzana');

// Contiene objeto que coincide
expect(usuarios).toContainEqual({ id: 1, nombre: 'Juan' });

// Longitud
expect(array).toHaveLength(3);

// Instancia de Array
expect(array).toBeInstanceOf(Array);
```

## Matchers de Objetos

```javascript
// Tiene propiedad
expect(objeto).toHaveProperty('nombre');
expect(objeto).toHaveProperty('direccion.ciudad', 'Madrid');

// Instancia de clase
expect(objeto).toBeInstanceOf(Usuario);

// Coincide parcialmente con objeto
expect(usuario).toMatchObject({ 
  nombre: 'Juan',
  edad: 25 
});
```

## Matchers de Excepciones/Errores

```javascript
// Lanza error
expect(() => funcionPeligrosa()).toThrow();

// Lanza error específico
expect(() => funcionPeligrosa()).toThrow('Error específico');
expect(() => funcionPeligrosa()).toThrow(/error/i);

// Lanza tipo de error específico
expect(() => funcionPeligrosa()).toThrow(TypeError);
```

## Matchers de Promesas (Asíncronas)

```javascript
// Resuelve
await expect(promesa).resolves.toBe('resultado');
await expect(promesa).resolves.toEqual({ data: 'ok' });

// Rechaza
await expect(promesa).rejects.toThrow();
await expect(promesa).rejects.toThrow('Error');
```

## Matchers de Funciones (Mocks)

```javascript
// Función fue llamada
expect(mockFn).toHaveBeenCalled();
expect(mockFn).toBeCalled();

// Número de llamadas
expect(mockFn).toHaveBeenCalledTimes(2);

// Llamada con argumentos específicos
expect(mockFn).toHaveBeenCalledWith('arg1', 'arg2');
expect(mockFn).toHaveBeenLastCalledWith('ultimo', 'arg');

// Primera/última llamada
expect(mockFn).toHaveBeenNthCalledWith(1, 'primer', 'arg');

// Retornó valor específico
expect(mockFn).toHaveReturnedWith('valor');
expect(mockFn).toHaveLastReturnedWith('ultimo valor');
```

## Matchers Especiales

```javascript
// Cualquier cosa excepto null/undefined
expect(valor).toEqual(expect.anything());

// Cualquier número
expect(valor).toEqual(expect.any(Number));

// Cualquier string
expect(valor).toEqual(expect.any(String));

// Array que contiene
expect(array).toEqual(expect.arrayContaining([1, 2]));

// Objeto que contiene
expect(objeto).toEqual(expect.objectContaining({
  nombre: 'Juan'
}));

// String que contiene
expect(texto).toEqual(expect.stringContaining('hola'));

// String que coincide con regex
expect(texto).toEqual(expect.stringMatching(/patrón/));
```

## Negaciones

Cualquier matcher se puede negar con `.not`:

```javascript
expect(valor).not.toBe(5);
expect(array).not.toContain('elemento');
expect(funcion).not.toThrow();
expect(objeto).not.toHaveProperty('inexistente');
```