 # Advent of Code 2026 in ~~C#~~ C-

My butchered [Advent of Code 2026](https://adventofcode.com/2026) solutions, written in ~~C#~~ C-

branchless where possible, using `stackalloc`, bitmaps and bit twiddling.
Expect `unsafe` code and very dense formatting.

> `<NR>#` comment is not fully relevant to code

## Index

| Day | Status |
|---|---|
| [Day 1](#day-1) | ** |
| Day 2 | todo |
| Day 3 | todo |
| Day 4 | todo |
| [Day 5](#day-5) | Haven't done |
| [Day 6](#day-6) | Tried but failed... |
| [Day 7](#day-7) | todo |
| [Day 8](#day-8) | ** |
| Day 9 | todo |
| Day 10 | todo |
| Day 11 | todo |
| Day 12 | todo |

## Running

Requires .NET 8 or newer, with `AllowUnsafeBlocks` enabled in the `.csproj`:

```xml
<PropertyGroup>
  <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
</PropertyGroup>
```

All solutions use these type aliases:

```csharp
using u8 = byte;
using u16 = System.UInt16;
using u32 = System.UInt32;
using u64 = System.UInt64;
using i8 = sbyte;
using i16 = System.Int16;
using i32 = System.Int32;
using i64 = System.Int64;
using pl = nuint;
```
---

## Day 1

[Puzzle](https://adventofcode.com/2026/day/1) · Dusty Shed: find the most and least common IDs in a list of container labels.

- Part 1: count every ID, take the three most frequent, multiply them
- Part 2: same counts, take the three least frequent, multiply them

<details>
<summary>Show code</summary>

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Runtime.CompilerServices;

static class mw {
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	public static i32 b2i(bool b) => Unsafe.As<bool, u8>(ref b);
}

static unsafe class Day01 {
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	static void push(i32 *c, i32 *id, i32 vc, i32 vi) { /* keep 3 greatest counts sorted descending */
		for (i32 k =0; k <3; k++) {
			i32 m =-mw.b2i(vc >c[k]), tc =c[k], ti =id[k]; /* m =-1 if value beats k[x] */
			c[k] =vc &m |tc &~m;    vc =tc &m |vc &~m;
			/* ^branchless m ? vc : tc*/
			/* c[0,1,2] takes highest */
			id[k] =vi &m |ti &~m;   vi =ti &m |vi &~m;
			
		}
	}

	static void Main() {
		Dictionary<i32, i32> counts =new(); /* id -> occurrences */

		foreach (string line in File.ReadLines("day_1.txt")) {
			i32 v =i32.Parse(line);
			counts[v] =counts.GetValueOrDefault(v) +1;
		}
		i32 *//:
			top_c =stackalloc i32[3], 
			top_id =stackalloc i32[3],
			bot_c =stackalloc i32[3], 
			bot_id =stackalloc i32[3];
		new Span<i32>(top_c, 3).Fill(i32.MinValue);
		new Span<i32>(bot_c, 3).Fill(i32.MinValue);

		foreach (KeyValuePair<i32, i32> e in counts) {
			push(top_c, top_id, e.Value, e.Key);  /* most common */
			push(bot_c, bot_id, -e.Value, e.Key); /* negated count: least common becomes largest */
		}
		Console.WriteLine
			($"Part 1: {(i64)top_id[0] *top_id[1] *top_id[2]}\n"+
			$"Part 2: {(i64)bot_id[0] * bot_id[1] * bot_id[2]}");
	}
}
```

</details>

[↑ Back to index](#index)

---


## Day 8

[Puzzle](https://adventofcode.com/2026/day/8) · Word Pass: generate a mountain pass password from a short seed that is stretched into a huge string.

Part 1: read a length of password from a repeated seed, at a start and length given.

Part 2: same password, but the password start is increased by 100000000000000, which is WAYY to big to simply build the string out.

<details>
<summary>Show code</summary>
	
```csharp
using System;
using System.IO;
using System.Runtime.CompilerServices;

static unsafe class Day08 {
	/* letter at 0-based position p: walk back through the step that wrote it until p lands inside the seed */

	/* hardcoded puzzle inputs */
	const string seed =/* Seed for puzzel*/;	/* <NR># dont include puzzle inputs in github */
	const i32 plen = /* length for puzzle pword */, start = /* start index for pword*/;
	const i64 shift =100000000000000;
	static char at(i64 p) {
		i32 sl =seed.Length; /* seed.Length can only be calculated at runtime ;-; */

		while (p >=sl) {
			i64 t =p -sl, n =(i64)((Math.Sqrt(8.0 *t +1) -1) /2); /* n(n+1)/2 <= t: first guess */
			while (n *(n +1) /2 <=t) n++; /* smallest n with sl +n(n+1)/2 >p, i.e. the step that wrote p */
			while (n >1 && (n -1) *n /2 >t) n--;
			p =2 *n -2 -(t -(n -1) *n /2); /* offset i in step n reads letter 2n-2-i */
		}
		return seed[(i32)p];
	}


	static void Main() {
		Span<char> //:
			part_1 =stackalloc char[plen],
			part_2 =stackalloc char[plen];

		for (i32 i =0; i <plen; i++) {
			part_1[i] =at(start -1 +i);
			part_2[i] =at(shift +start -1 +i);
		}
		Console.WriteLine
			($"Part 1: {new string(part_1)}\n"+
			$"Part 2: {new string(part_2)}");
	}
}
```

</details>

[↑ Back to index](#index)
