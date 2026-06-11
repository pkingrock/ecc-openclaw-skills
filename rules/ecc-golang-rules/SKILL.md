---
name: ecc-golang-rules
description: Go specific coding conventions covering gofmt, interface design, error wrapping, and idiomatic Go patterns.
user-invocable: false
tags: [golang, go, conventions, error-handling]
---

# Go Coding Style

Extends common coding rules with Go specific content.

## Formatting

- **gofmt** and **goimports** are mandatory — no style debates

## Design Principles

- Accept interfaces, return structs
- Keep interfaces small (1-3 methods)

## Error Handling

Always wrap errors with context:

```go
if err != nil {
    return fmt.Errorf("failed to create user: %w", err)
}
```

### Sentinel Errors

```go
package domain

import "errors"

var (
    ErrNotFound     = errors.New("not found")
    ErrUnauthorized = errors.New("unauthorized")
    ErrConflict     = errors.New("conflict")
)

// Check errors with errors.Is
if errors.Is(err, domain.ErrNotFound) {
    // handle not found
}
```

## Concurrency

- Use channels for communication between goroutines
- Use `sync.Mutex` for protecting shared state
- Always handle context cancellation
- Use `errgroup` for concurrent operations with error handling

## Testing

```go
func TestGetUser(t *testing.T) {
    // Table-driven tests
    tests := []struct {
        name    string
        input   string
        want    *User
        wantErr error
    }{
        {"valid user", "123", &User{ID: "123"}, nil},
        {"not found", "999", nil, ErrNotFound},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got, err := GetUser(tt.input)
            if !errors.Is(err, tt.wantErr) {
                t.Errorf("GetUser() error = %v, wantErr %v", err, tt.wantErr)
            }
            if !reflect.DeepEqual(got, tt.want) {
                t.Errorf("GetUser() = %v, want %v", got, tt.want)
            }
        })
    }
}
```

## Package Organization

- Keep packages focused and small
- Use `internal/` for non-exported packages
- Avoid circular dependencies
- Name packages after what they provide, not what they contain

## Reference

See skill `ecc-error-handling` for comprehensive Go error handling patterns.
