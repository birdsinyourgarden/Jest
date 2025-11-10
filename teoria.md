# Matchers de Jest con Ejemplos

## 1. Matchers de Igualdad

### toBe() - Igualdad estricta

**Código: `equality.js`**
```javascript
function getNumber() {
  return 5;
}

function getString() {
  return 'hello';
}

function getBoolean() {
  return true;
}

module.exports = { getNumber, getString, getBoolean };
```

**Test: `equality.test.js`**
```javascript
const { getNumber, getString, getBoolean } = require('./equality');

describe('toBe() - Strict equality', () => {
  test('number equality', () => {
    expect(getNumber()).toBe(5);
    expect(getNumber()).not.toBe(3);
  });

  test('string equality', () => {
    expect(getString()).toBe('hello');
  });

  test('boolean equality', () => {
    expect(getBoolean()).toBe(true);
  });
});
```

---

### toEqual() - Igualdad de contenido

**Código: `objects.js`**
```javascript
function getUser() {
  return {
    name: 'John',
    age: 25,
    email: 'john@example.com'
  };
}

function getArray() {
  return [1, 2, 3, 4, 5];
}

function getNestedObject() {
  return {
    user: {
      name: 'Jane',
      address: {
        city: 'Madrid',
        country: 'Spain'
      }
    }
  };
}

module.exports = { getUser, getArray, getNestedObject };
```

**Test: `objects.test.js`**
```javascript
const { getUser, getArray, getNestedObject } = require('./objects');

describe('toEqual() - Content equality', () => {
  test('object equality', () => {
    expect(getUser()).toEqual({
      name: 'John',
      age: 25,
      email: 'john@example.com'
    });
  });

  test('array equality', () => {
    expect(getArray()).toEqual([1, 2, 3, 4, 5]);
  });

  test('nested object equality', () => {
    expect(getNestedObject()).toEqual({
      user: {
        name: 'Jane',
        address: {
          city: 'Madrid',
          country: 'Spain'
        }
      }
    });
  });
});
```

---

### toStrictEqual() - Igualdad estricta de estructura

**Código: `strictEquality.js`**
```javascript
function getObjectWithUndefined() {
  return { a: undefined, b: 2 };
}

function getObjectWithoutProperty() {
  return { b: 2 };
}

module.exports = { getObjectWithUndefined, getObjectWithoutProperty };
```

**Test: `strictEquality.test.js`**
```javascript
const { getObjectWithUndefined, getObjectWithoutProperty } = require('./strictEquality');

describe('toStrictEqual() - Strict structure equality', () => {
  test('passes with matching undefined properties', () => {
    expect(getObjectWithUndefined()).toStrictEqual({ a: undefined, b: 2 });
  });

  test('toEqual ignores undefined vs missing property', () => {
    // toEqual treats {a: undefined} same as {}
    expect(getObjectWithUndefined()).toEqual(getObjectWithoutProperty());
  });

  test('toStrictEqual differentiates undefined vs missing', () => {
    // toStrictEqual requires exact structure
    expect(getObjectWithUndefined()).not.toStrictEqual(getObjectWithoutProperty());
  });
});
```

---

## 2. Matchers de Truthiness

**Código: `truthiness.js`**
```javascript
function getNull() {
  return null;
}

function getUndefined() {
  return undefined;
}

function getZero() {
  return 0;
}

function getEmptyString() {
  return '';
}

function getTrueValue() {
  return true;
}

function getFalseValue() {
  return false;
}

function getNaN() {
  return NaN;
}

module.exports = { 
  getNull, 
  getUndefined, 
  getZero, 
  getEmptyString, 
  getTrueValue, 
  getFalseValue,
  getNaN 
};
```

**Test: `truthiness.test.js`**
```javascript
const { 
  getNull, 
  getUndefined, 
  getZero, 
  getEmptyString, 
  getTrueValue, 
  getFalseValue,
  getNaN 
} = require('./truthiness');

describe('Truthiness matchers', () => {
  test('toBeTruthy()', () => {
    expect(getTrueValue()).toBeTruthy();
    expect(1).toBeTruthy();
    expect('hello').toBeTruthy();
    expect([]).toBeTruthy();
    expect({}).toBeTruthy();
  });

  test('toBeFalsy()', () => {
    expect(getFalseValue()).toBeFalsy();
    expect(getNull()).toBeFalsy();
    expect(getUndefined()).toBeFalsy();
    expect(getZero()).toBeFalsy();
    expect(getEmptyString()).toBeFalsy();
    expect(getNaN()).toBeFalsy();
  });

  test('toBeNull()', () => {
    expect(getNull()).toBeNull();
    expect(getUndefined()).not.toBeNull();
  });

  test('toBeUndefined()', () => {
    expect(getUndefined()).toBeUndefined();
    expect(getNull()).not.toBeUndefined();
  });

  test('toBeDefined()', () => {
    expect(getTrueValue()).toBeDefined();
    expect(getNull()).toBeDefined();
    expect(getZero()).toBeDefined();
  });
});
```

---

## 3. Matchers Numéricos

**Código: `numbers.js`**
```javascript
function add(a, b) {
  return a + b;
}

function multiply(a, b) {
  return a * b;
}

function divide(a, b) {
  return a / b;
}

function getPI() {
  return Math.PI;
}

function parseInteger(str) {
  return parseInt(str);
}

module.exports = { add, multiply, divide, getPI, parseInteger };
```

**Test: `numbers.test.js`**
```javascript
const { add, multiply, divide, getPI, parseInteger } = require('./numbers');

describe('Number matchers', () => {
  test('toBeGreaterThan()', () => {
    expect(add(5, 3)).toBeGreaterThan(7);
    expect(multiply(4, 5)).toBeGreaterThan(19);
  });

  test('toBeGreaterThanOrEqual()', () => {
    expect(add(5, 5)).toBeGreaterThanOrEqual(10);
    expect(multiply(3, 3)).toBeGreaterThanOrEqual(9);
  });

  test('toBeLessThan()', () => {
    expect(add(2, 2)).toBeLessThan(5);
    expect(divide(10, 3)).toBeLessThan(4);
  });

  test('toBeLessThanOrEqual()', () => {
    expect(add(3, 3)).toBeLessThanOrEqual(6);
    expect(multiply(2, 2)).toBeLessThanOrEqual(5);
  });

  test('toBeCloseTo() - floating point', () => {
    expect(add(0.1, 0.2)).toBeCloseTo(0.3);
    expect(divide(10, 3)).toBeCloseTo(3.333, 2);
    expect(getPI()).toBeCloseTo(3.14, 2);
  });

  test('toBeNaN()', () => {
    expect(parseInteger('not a number')).toBeNaN();
    expect(divide(0, 0)).toBeNaN();
  });
});
```

---

## 4. Matchers de Strings

**Código: `strings.js`**
```javascript
function getEmail() {
  return 'user@example.com';
}

function getFullName() {
  return 'John Doe';
}

function getDescription() {
  return 'This is a sample description with multiple words';
}

function getPhoneNumber() {
  return '+34-123-456-789';
}

function getPassword() {
  return 'MyP@ssw0rd';
}

module.exports = { 
  getEmail, 
  getFullName, 
  getDescription, 
  getPhoneNumber,
  getPassword 
};
```

**Test: `strings.test.js`**
```javascript
const { 
  getEmail, 
  getFullName, 
  getDescription, 
  getPhoneNumber,
  getPassword 
} = require('./strings');

describe('String matchers', () => {
  test('toContain() - substring', () => {
    expect(getEmail()).toContain('@');
    expect(getEmail()).toContain('example');
    expect(getFullName()).toContain('John');
    expect(getDescription()).toContain('sample');
  });

  test('toMatch() - regex pattern', () => {
    // Email pattern
    expect(getEmail()).toMatch(/^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$/);
    
    // Phone number pattern
    expect(getPhoneNumber()).toMatch(/^\+\d{2}-\d{3}-\d{3}-\d{3}$/);
    
    // Password has uppercase, lowercase, number, special char
    expect(getPassword()).toMatch(/[A-Z]/);
    expect(getPassword()).toMatch(/[a-z]/);
    expect(getPassword()).toMatch(/[0-9]/);
    expect(getPassword()).toMatch(/[@$!%*?&]/);
  });

  test('toMatch() - simple string', () => {
    expect(getFullName()).toMatch('Doe');
    expect(getDescription()).toMatch('description');
  });

  test('toHaveLength()', () => {
    expect(getEmail()).toHaveLength(17);
    expect(getFullName()).toHaveLength(8);
    expect(getPassword()).toHaveLength(10);
  });
});
```

---

## 5. Matchers de Arrays

**Código: `arrays.js`**
```javascript
function getFruits() {
  return ['apple', 'banana', 'orange', 'grape'];
}

function getNumbers() {
  return [1, 2, 3, 4, 5];
}

function getUsers() {
  return [
    { id: 1, name: 'John' },
    { id: 2, name: 'Jane' },
    { id: 3, name: 'Bob' }
  ];
}

function getEmptyArray() {
  return [];
}

function getMixedArray() {
  return [1, 'hello', true, null, { key: 'value' }];
}

module.exports = { 
  getFruits, 
  getNumbers, 
  getUsers, 
  getEmptyArray,
  getMixedArray 
};
```

**Test: `arrays.test.js`**
```javascript
const { 
  getFruits, 
  getNumbers, 
  getUsers, 
  getEmptyArray,
  getMixedArray 
} = require('./arrays');

describe('Array matchers', () => {
  test('toContain() - primitive element', () => {
    expect(getFruits()).toContain('banana');
    expect(getNumbers()).toContain(3);
    expect(getMixedArray()).toContain('hello');
    expect(getMixedArray()).toContain(true);
  });

  test('toContainEqual() - object element', () => {
    expect(getUsers()).toContainEqual({ id: 2, name: 'Jane' });
    expect(getMixedArray()).toContainEqual({ key: 'value' });
  });

  test('toHaveLength()', () => {
    expect(getFruits()).toHaveLength(4);
    expect(getNumbers()).toHaveLength(5);
    expect(getUsers()).toHaveLength(3);
    expect(getEmptyArray()).toHaveLength(0);
    expect(getMixedArray()).toHaveLength(5);
  });

  test('toBeInstanceOf(Array)', () => {
    expect(getFruits()).toBeInstanceOf(Array);
    expect(getNumbers()).toBeInstanceOf(Array);
    expect(getEmptyArray()).toBeInstanceOf(Array);
  });
});
```

---

## 6. Matchers de Objetos

**Código: `objectMatchers.js`**
```javascript
class User {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }
}

function getUser() {
  return {
    id: 1,
    name: 'John',
    email: 'john@example.com',
    address: {
      city: 'Madrid',
      country: 'Spain'
    }
  };
}

function createUserInstance() {
  return new User('Jane', 30);
}

function getProduct() {
  return {
    id: 100,
    name: 'Laptop',
    price: 999.99,
    specs: {
      ram: '16GB',
      storage: '512GB'
    }
  };
}

module.exports = { getUser, createUserInstance, getProduct, User };
```

**Test: `objectMatchers.test.js`**
```javascript
const { getUser, createUserInstance, getProduct, User } = require('./objectMatchers');

describe('Object matchers', () => {
  test('toHaveProperty() - simple property', () => {
    expect(getUser()).toHaveProperty('name');
    expect(getUser()).toHaveProperty('email');
    expect(getUser()).toHaveProperty('id');
  });

  test('toHaveProperty() - with value', () => {
    expect(getUser()).toHaveProperty('name', 'John');
    expect(getUser()).toHaveProperty('id', 1);
  });

  test('toHaveProperty() - nested property', () => {
    expect(getUser()).toHaveProperty('address.city');
    expect(getUser()).toHaveProperty('address.city', 'Madrid');
    expect(getProduct()).toHaveProperty('specs.ram', '16GB');
  });

  test('toBeInstanceOf()', () => {
    expect(createUserInstance()).toBeInstanceOf(User);
    expect(getUser()).toBeInstanceOf(Object);
    expect([]).toBeInstanceOf(Array);
  });

  test('toMatchObject() - partial match', () => {
    expect(getUser()).toMatchObject({
      name: 'John',
      email: 'john@example.com'
    });

    expect(getProduct()).toMatchObject({
      name: 'Laptop',
      price: 999.99
    });

    expect(getUser()).toMatchObject({
      address: {
        city: 'Madrid'
      }
    });
  });
});
```

---

## 7. Matchers de Excepciones/Errores

**Código: `errors.js`**
```javascript
function divide(a, b) {
  if (b === 0) {
    throw new Error('Cannot divide by zero');
  }
  return a / b;
}

function validateAge(age) {
  if (age < 0) {
    throw new Error('Age cannot be negative');
  }
  if (age > 150) {
    throw new Error('Age is too high');
  }
  return age;
}

function parseJSON(str) {
  if (!str) {
    throw new TypeError('Input cannot be empty');
  }
  return JSON.parse(str);
}

function accessProperty(obj, key) {
  if (!obj) {
    throw new ReferenceError('Object is null or undefined');
  }
  return obj[key];
}

module.exports = { divide, validateAge, parseJSON, accessProperty };
```

**Test: `errors.test.js`**
```javascript
const { divide, validateAge, parseJSON, accessProperty } = require('./errors');

describe('Error matchers', () => {
  test('toThrow() - any error', () => {
    expect(() => divide(10, 0)).toThrow();
    expect(() => validateAge(-5)).toThrow();
    expect(() => parseJSON('')).toThrow();
  });

  test('toThrow() - specific error message', () => {
    expect(() => divide(10, 0)).toThrow('Cannot divide by zero');
    expect(() => validateAge(-5)).toThrow('Age cannot be negative');
    expect(() => validateAge(200)).toThrow('Age is too high');
  });

  test('toThrow() - regex pattern', () => {
    expect(() => divide(10, 0)).toThrow(/divide/i);
    expect(() => validateAge(-5)).toThrow(/negative/);
    expect(() => parseJSON('')).toThrow(/empty/i);
  });

  test('toThrow() - error type', () => {
    expect(() => parseJSON('')).toThrow(TypeError);
    expect(() => accessProperty(null, 'key')).toThrow(ReferenceError);
    expect(() => divide(10, 0)).toThrow(Error);
  });

  test('not.toThrow() - successful execution', () => {
    expect(() => divide(10, 2)).not.toThrow();
    expect(() => validateAge(25)).not.toThrow();
    expect(() => parseJSON('{"key": "value"}')).not.toThrow();
  });
});
```

---

## 8. Matchers de Promesas (Asíncronas)

**Código: `promises.js`**
```javascript
function fetchUser(id) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (id > 0) {
        resolve({ id, name: 'John', email: 'john@example.com' });
      } else {
        reject(new Error('Invalid user ID'));
      }
    }, 100);
  });
}

function fetchData(success = true) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (success) {
        resolve({ data: 'Success!' });
      } else {
        reject(new Error('Failed to fetch data'));
      }
    }, 100);
  });
}

async function asyncAdd(a, b) {
  return new Promise((resolve) => {
    setTimeout(() => resolve(a + b), 50);
  });
}

async function asyncDivide(a, b) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (b === 0) {
        reject(new Error('Division by zero'));
      } else {
        resolve(a / b);
      }
    }, 50);
  });
}

module.exports = { fetchUser, fetchData, asyncAdd, asyncDivide };
```

**Test: `promises.test.js`**
```javascript
const { fetchUser, fetchData, asyncAdd, asyncDivide } = require('./promises');

describe('Promise matchers', () => {
  test('resolves - basic', async () => {
    await expect(fetchData(true)).resolves.toEqual({ data: 'Success!' });
  });

  test('resolves - with user data', async () => {
    await expect(fetchUser(1)).resolves.toEqual({
      id: 1,
      name: 'John',
      email: 'john@example.com'
    });
  });

  test('resolves - with property check', async () => {
    await expect(fetchUser(2)).resolves.toHaveProperty('name');
    await expect(fetchUser(2)).resolves.toHaveProperty('id', 2);
  });

  test('resolves - with number', async () => {
    await expect(asyncAdd(5, 3)).resolves.toBe(8);
    await expect(asyncDivide(10, 2)).resolves.toBe(5);
  });

  test('rejects - basic', async () => {
    await expect(fetchData(false)).rejects.toThrow();
  });

  test('rejects - specific error', async () => {
    await expect(fetchUser(-1)).rejects.toThrow('Invalid user ID');
    await expect(asyncDivide(10, 0)).rejects.toThrow('Division by zero');
  });

  test('rejects - error pattern', async () => {
    await expect(fetchData(false)).rejects.toThrow(/fetch/i);
    await expect(asyncDivide(5, 0)).rejects.toThrow(/zero/i);
  });

  test('rejects - error type', async () => {
    await expect(fetchUser(-1)).rejects.toThrow(Error);
  });
});
```

---

## 9. Matchers Especiales

**Código: `special.js`**
```javascript
function getRandomData() {
  return {
    id: Math.random(),
    name: 'Random User',
    timestamp: Date.now(),
    active: true
  };
}

function createUser(name, age, email) {
  return {
    name,
    age,
    email,
    createdAt: new Date()
  };
}

function getMixedArray() {
  return [1, 'hello', true, { key: 'value' }, null];
}

function getPartialUser() {
  return {
    id: 123,
    name: 'John',
    email: 'john@example.com',
    extraField: 'extra'
  };
}

module.exports = { 
  getRandomData, 
  createUser, 
  getMixedArray, 
  getPartialUser 
};
```

**Test: `special.test.js`**
```javascript
const { 
  getRandomData, 
  createUser, 
  getMixedArray, 
  getPartialUser 
} = require('./special');

describe('Special matchers', () => {
  test('expect.anything() - not null or undefined', () => {
    expect(getRandomData()).toEqual({
      id: expect.anything(),
      name: expect.anything(),
      timestamp: expect.anything(),
      active: expect.anything()
    });
  });

  test('expect.any(Type) - type checking', () => {
    const user = createUser('John', 25, 'john@example.com');
    
    expect(user).toEqual({
      name: expect.any(String),
      age: expect.any(Number),
      email: expect.any(String),
      createdAt: expect.any(Date)
    });

    expect(getRandomData().id).toEqual(expect.any(Number));
    expect(getRandomData().active).toEqual(expect.any(Boolean));
  });

  test('expect.arrayContaining() - contains subset', () => {
    const mixedArray = getMixedArray();
    
    expect(mixedArray).toEqual(expect.arrayContaining([1, 'hello']));
    expect(mixedArray).toEqual(expect.arrayContaining([true]));
    
    // Order doesn't matter
    expect([3, 1, 2]).toEqual(expect.arrayContaining([1, 2]));
  });

  test('expect.objectContaining() - contains subset', () => {
    const user = getPartialUser();
    
    expect(user).toEqual(expect.objectContaining({
      id: 123,
      name: 'John'
    }));

    expect(user).toEqual(expect.objectContaining({
      email: 'john@example.com'
    }));

    // Can combine with expect.any()
    expect(createUser('Jane', 30, 'jane@example.com')).toEqual(
      expect.objectContaining({
        name: 'Jane',
        age: expect.any(Number),
        createdAt: expect.any(Date)
      })
    );
  });

  test('expect.stringContaining() - substring', () => {
    expect('Hello World').toEqual(expect.stringContaining('World'));
    expect('test@example.com').toEqual(expect.stringContaining('@'));
    
    const user = getPartialUser();
    expect(user.email).toEqual(expect.stringContaining('john'));
  });

  test('expect.stringMatching() - regex pattern', () => {
    expect('test@example.com').toEqual(expect.stringMatching(/@/));
    expect('Hello123').toEqual(expect.stringMatching(/\d+/));
    expect('+34-123-456').toEqual(expect.stringMatching(/^\+\d{2}-\d{3}-\d{3}$/));
  });

  test('Combining special matchers', () => {
    const data = {
      users: [
        { id: 1, name: 'John', email: 'john@example.com' },
        { id: 2, name: 'Jane', email: 'jane@example.com' }
      ],
      timestamp: Date.now(),
      version: '1.0.0'
    };

    expect(data).toEqual({
      users: expect.arrayContaining([
        expect.objectContaining({
          id: expect.any(Number),
          name: expect.any(String),
          email: expect.stringContaining('@')
        })
      ]),
      timestamp: expect.any(Number),
      version: expect.stringMatching(/\d+\.\d+\.\d+/)
    });
  });
});
```

---

## 10. Ejemplo Completo Real

**Código: `userService.js`**
```javascript
class UserService {
  constructor() {
    this.users = [];
  }

  addUser(name, email, age) {
    if (!name || !email) {
      throw new Error('Name and email are required');
    }

    if (age < 18) {
      throw new Error('User must be 18 or older');
    }

    if (!email.includes('@')) {
      throw new Error('Invalid email format');
    }

    const user = {
      id: this.users.length + 1,
      name,
      email,
      age,
      createdAt: new Date()
    };

    this.users.push(user);
    return user;
  }

  getUserById(id) {
    return this.users.find(user => user.id === id);
  }

  getAllUsers() {
    return this.users;
  }

  updateUser(id, updates) {
    const user = this.getUserById(id);
    if (!user) {
      throw new Error('User not found');
    }

    Object.assign(user, updates);
    return user;
  }

  deleteUser(id) {
    const index = this.users.findIndex(user => user.id === id);
    if (index === -1) {
      return false;
    }

    this.users.splice(index, 1);
    return true;
  }

  getUsersByAgeRange(minAge, maxAge) {
    return this.users.filter(user => 
      user.age >= minAge && user.age <= maxAge
    );
  }
}

module.exports = UserService;
```

**Test: `userService.test.js`**
```javascript
const UserService = require('./userService');

describe('UserService - Complete Example', () => {
  let service;

  beforeEach(() => {
    service = new UserService();
  });

  describe('addUser()', () => {
    test('should add a valid user', () => {
      const user = service.addUser('John Doe', 'john@example.com', 25);

      expect(user).toHaveProperty('id');
      expect(user).toHaveProperty('name', 'John Doe');
      expect(user).toHaveProperty('email', 'john@example.com');
      expect(user).toHaveProperty('age', 25);
      expect(user).toHaveProperty('createdAt');
      expect(user.createdAt).toBeInstanceOf(Date);
    });

    test('should throw error for missing name', () => {
      expect(() => {
        service.addUser('', 'john@example.com', 25);
      }).toThrow('Name and email are required');
    });

    test('should throw error for missing email', () => {
      expect(() => {
        service.addUser('John', '', 25);
      }).toThrow('Name and email are required');
    });

    test('should throw error for underage user', () => {
      expect(() => {
        service.addUser('Minor', 'minor@example.com', 15);
      }).toThrow('User must be 18 or older');
    });

    test('should throw error for invalid email', () => {
      expect(() => {
        service.addUser('John', 'invalid-email', 25);
      }).toThrow('Invalid email format');
    });

    test('should assign incremental IDs', () => {
      const user1 = service.addUser('John', 'john@example.com', 25);
      const user2 = service.addUser('Jane', 'jane@example.com', 30);

      expect(user1.id).toBe(1);
      expect(user2.id).toBe(2);
    });
  });

  describe('getUserById()', () => {
    test('should return user by ID', () => {
      service.addUser('John', 'john@example.com', 25);
      const user = service.getUserById(1);

      expect(user).toBeDefined();
      expect(user.name).toBe('John');
    });

    test('should return undefined for non-existent ID', () => {
      expect(service.getUserById(999)).toBeUndefined();
    });
  });

  describe('getAllUsers()', () => {
    test('should return empty array initially', () => {
      expect(service.getAllUsers()).toEqual([]);
      expect(service.getAllUsers()).toHaveLength(0);
    });

    test('should return all users', () => {
      service.addUser('John', 'john@example.com', 25);
      service.addUser('Jane', 'jane@example.com', 30);

      const users = service.getAllUsers();

      expect(users).toHaveLength(2);
      expect(users).toEqual(
        expect.arrayContaining([
          expect.objectContaining({ name: 'John' }),
          expect.objectContaining({ name: 'Jane' })
        ])
      );
    });
  });

  describe('updateUser()', () => {
    test('should update user successfully', () => {
      service.addUser('John', 'john@example.com', 25);
      const updated = service.updateUser(1, { age: 26 });

      expect(updated.age).toBe(26);
      expect(updated.name).toBe('John'); // unchanged
    });

    test('should throw error for non-existent user', () => {
      expect(() => {
        service.updateUser(999, { age: 30 });
      }).toThrow('User not found');
    });
  });

  describe('deleteUser()', () => {
    test('should delete user successfully', () => {
      service.addUser('John', 'john@example.com', 25);
      const result = service.deleteUser(1);

      expect(result).toBe(true);
      expect(service.getAllUsers()).toHaveLength(0);
    });

    test('should return false for non-existent user', () => {
      const result = service.deleteUser(999);
      expect(result).toBe(false);
    });
  });

  describe('getUsersByAgeRange()', () => {
    beforeEach(() => {
      service.addUser('Teen', 'teen@example.com', 18);
      service.addUser('Young', 'young@example.com', 25);
      service.addUser('Adult', 'adult@example.com', 35);
      service.addUser('Senior', 'senior@example.com', 45);
    });

    test('should return users in age range', () => {
      const users = service.getUsersByAgeRange(20, 40);

      expect(users).toHaveLength(2);
      expect(users.every(u => u.age >= 20 && u.age <= 40)).toBe(true);
    });

    test('should return empty array if no matches', () => {
      const users = service.getUsersByAgeRange(50, 60);

      expect(users).toEqual([]);
      expect(users).toHaveLength(0);
    });

    test('should include boundary values', () => {
      const users = service.getUsersByAgeRange(25, 35);

      expect(users).toContainEqual(
        expect.objectContaining({ age: 25 })
      );
      expect(users).toContainEqual(
        expect.objectContaining({ age: 35 })
      );
    });
  });
});
```

---
