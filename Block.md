# Block structure

A block is the basic unit of organization.

A block consists, abstractly, of:

1. Start time
2. End time
3. Color
4. Title
5. Description
6. Tags
7. Id

The Id should be a unique number. It is up to the serverside to make sure that ids are, in fact, unique.

Futurely, more data, such as creator, who has access, and possibly more.

## Backend structure

```go
type block struct {
        Id int

	Start time.Time
	End time.Time //start and end time should be in the same day!
	
	Color int
        Title string
	Desc string

        Tags []string
}
```

## Frontend structure

A block is represented as a dictionary with the following properties:

* `id`
* `year`
* `month`
* `day`
* `startHour`
* `startMinute`
* `endHour`
* `endMinute`
* `color` (as a number)
* `title` (a string)
* `desc` (a string)
* `tags` (a list of strings)

Example block:

```javascript
{id:99,
year:2019, month:1, day:20,
startHour:10, startMinute:0,
endHour:12, endMinute:0,
color:0xFF0000,
title:"blah", desc:"el blah",
tags:["blah","blahblah"]}
```