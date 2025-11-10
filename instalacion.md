# Jest: Framework de Testing para JavaScript

## ¿Qué es Jest?

**Jest** es un framework de testing desarrollado por Meta (Facebook) que se ha convertido en el estándar para testing en JavaScript y TypeScript.

### Características principales

- **Zero Config**: Funciona sin configuración inicial
- **Rápido**: Ejecuta tests en paralelo
- **Todo incluido**: Assertions, mocks, cobertura integrada
- **Mensajes claros**: Errores fáciles de entender
- **Watch Mode**: Re-ejecuta tests automáticamente
- **Cobertura**: Reportes detallados incluidos

### ¿Para qué sirve?

- Testear funciones y módulos JavaScript
- Verificar que tu código funciona correctamente
- Detectar bugs antes de producción
- Facilitar el refactoring con confianza
- Documentar cómo usar tu código

---

### Instalación
```bash
npm init -y
npm install --save-dev jest
```

### package.json
```json
{
  "scripts": {
    "test": "jest",
    "test:coverage": "jest --coverage"
  }
}
```
### Cear tu primer test 
[Documentación oficial de Jest - Getting Started](https://jestjs.io/docs/getting-started)

### Archivo: `sum.js`
```javascript
function sum(a, b) {
  return a + b;
}

module.exports = sum;
```

### Archivo: `sum.test.js`
```javascript
const sum = require('./sum');

test('adds 1 + 2 to equal 3', () => {
  expect(sum(1, 2)).toBe(3);
});

test('adds 5 + 7 to equal 12', () => {
  expect(sum(5, 7)).toBe(12);
});
```


### Ejecutar
```bash
npm test                    # Tests
npm test -- --coverage      # Con cobertura
```

### .gitignore
```
node_modules/
coverage/
```

---
