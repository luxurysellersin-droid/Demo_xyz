# Language Guides

This project can expose APIs across multiple languages. Use or prune sections as needed.

## TypeScript / JavaScript

- Publishing and versioning
- JSDoc and TSDoc conventions
- Example

```ts
/** Adds two numbers */
export function add(a: number, b: number): number {
	return a + b;
}
```

## Python

- Packaging with pyproject.toml
- Docstrings (Google or NumPy style)
- Example

```python
def add(a: int, b: int) -> int:
	"""Add two integers and return the sum.

	Args:
		a: first integer
		b: second integer

	Returns:
		The sum of a and b.
	"""
	return a + b
```

## Go

- Package docs and examples
- Godoc comments
- Example

```go
// Add returns the sum of two integers.
func Add(a int, b int) int {
	return a + b
}
```