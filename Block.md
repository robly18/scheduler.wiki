# Block structure

A block is the basic unit of organization.

A block consists, abstractly, of:

1. Start time
2. End time
3. Color
4. Description

Futurely, more data, such as creator, who has access, and possibly more.

## Backend structure

```go
type block struct {
	Start time.Time
	End time.Time //start and end time should be in the same day!
	
	Color int
	Desc string
}
```

## Frontend structure

TBD