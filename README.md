# Advent of Code 2026 in ~~C#~~ C-

My butchered [Advent of Code 2026](https://adventofcode.com/2026) solutions, written in ~~C#~~ C-

branchless where possible, using `stackalloc`, bitmaps and bit twiddling.
Expect `unsafe` code and very dense formatting.

> `<NR>#` comment is not fully relevant to code

## Index

| Day | Status |
|---|---|
| [Day 1](#day-1) | ⭐⭐ |
| Day 2 | todo |
| Day 3 | todo |
| Day 4 | todo |
| [Day 5](#day-5) | ⭐⭐ |
| [Day 6](#day-6) | ⭐⭐ |
| Day 7 | todo |
| Day 8 | todo |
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

using u8 = byte;
using u16 = System.UInt16;
using u32 = System.UInt32;
using u64 = System.UInt64;
using i8 = sbyte;
using i16 = System.Int16;
using i32 = System.Int32;
using i64 = System.Int64;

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

## Day 5

[Puzzle](https://adventofcode.com/2026/day/5) · Rhythmic Factory: find every number a "fancy microwave" can reach from its buttons.

- Part 1: expand all 3-press sequences into one buffer, sort, sum the distinct values
- Part 2: breadth-first search over values up to 4 digits, tracked with a bitmap

<details>
<summary>Show code</summary>

```csharp
using System;
using System.Runtime.CompilerServices;
using System.Runtime.InteropServices.Marshalling;
using u8 = byte;
using u16 = System.UInt16;
using u32 = System.UInt32;
using u64 = System.UInt64;
using i8 = sbyte;
using i16 = System.Int16;
using i32 = System.Int32;
using i64 = System.Int64;

unsafe readonly struct bitmap(u64 *w) {
	public bool this[u32 i] {// bitmap over a call-prov stackalloc u64
		get => (w[i >>6] >>(i32)(i &63) &1) !=0;
		set => w[i >>6] =w[i >>6] &~(1UL <<(i32)(i &63)) |mw.b2u(value) <<(i32)(i &63);
	}
}

static unsafe class mw {
	public static u64 b2u(bool x) =>*(u8 *)&x;

	static u64 rep(u64 v, u64 a, u64 b) {
		u64 s =0, p =1, dg, eq;
		u32 i;

		for (i =0; i <18; i++, p *=10) {
			dg =v /p %10;
			eq =b2u(dg ==a);
			s +=(dg +eq *b -eq *a) *b2u(p <=v |p ==1) *p;
		}
		return s;
	}

	/* octal digits read as denary (valid for v < 8^8) */
	static u64 oct(u64 v) {
		u64 s =0, p =1;
		u32 i;

		for (i =0; i <8; i++, v >>=3, p *=10) s +=(v &7) *p;

		return s;
	}

	/* x =[op, a, b, d]: compute every op, --> select by index */
	static u64 apply(u64 *x, u64 v) {
		u64 *r =stackalloc u64[6] { v *10 +x[1], v *x[1], v /x[3], rep(v, x[1], x[2]), oct(v), v /10 };

		return r[x[0]];
	}

	static void Main() {
		string[] t = "/* removed puzzle input */".Split(' ');
		u32 n =(u32)t.Length, cnt =1, lo =0, head =0, tail =1;
		u32 i, h;
		u64 *m = stackalloc u64[(i32)n *4];
		u64 *buf = stackalloc u64[(i32)(1 +n +n *n +n *n *n)];
		u64 *w = stackalloc u64[157]; /* provides for bitmap */
		u32 *q = stackalloc u32[10001]; /* part 2 for all possible outputs */
		bitmap seen = new(w);
		u64 s1 =0, s2 =0, prev =~0UL, v, r, msk;

		for (i = 0; i < n; i++) {
			string s = t[i][1..^1], u = s.TrimStart('*', '/');
			u64 * x = m + 4 * i;

			x[0] =s =="oct" ?4u :s =="bksp" ?5u :s[0] =='*' ?1u :s[0] =='/' ?2u :s.Contains("->") ?3u :0u;
			x[1] =x[0] ==3 ?(u64)(s[0] -'0') :x[0] <2 ?u64.Parse(u) :0;
			x[2] =x[0] ==3 ?(u64)(s[3] -'0') :0;
			x[3] =x[0] ==2 ?u64.Parse(u) :1;
		}

		/* part 1: expand 3 in one buffer, sort, sum uniques */
		for (u32 l =0, hi =1; l <3; l++, lo =hi, hi =cnt)
			for (u32 k =lo; k <hi; k++)
				for (i =0; i <n; i++) buf[cnt++] = apply(m +4 *i, buf[k]);

		new Span<u64>(buf, (i32)cnt).Sort();
		for (i =0; i <cnt; i++, prev =buf[i -1])
			s1 +=buf[i] *b2u(buf[i] !=prev);
		Console.WriteLine($"Part 1: {s1}");

		seen[0] =true;
		while (head < tail) /* breadth first search imp */
			for (i =0, h =head++; i <n; i++) {
				v =q[h];
				r =apply(m +4 *i, v);
				msk =0 -(9999 -r >>63);
				r =v &msk |r &~msk;
				q[tail] =(u32)r;
				tail +=(u32)b2u(!seen[(u32)r]);
				seen[(u32)r] =true;
			}

		for (i =0; i <tail; i++) s2 +=q[i]; /* acu for part 2 totals */
		Console.WriteLine($"Part 2: {s2}");
	}
}
```

</details>

[↑ Back to index](#index)

---

## Day 6

[Puzzle](https://adventofcode.com/2026/day/6) · Obscured Airfield: rebuild a tangled grid of lights from their wire connections.

- Part 1: walk the border, fill the interior from shared neighbours, take the middle light
- Part 2: orient the grid using lights 1, 2 and 3, then find light 2026 with Cramer's rule

<details>
<summary>Show code</summary>

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Runtime.CompilerServices;

using u8 = byte;
using u16 = System.UInt16;
using u32 = System.UInt32;
using u64 = System.UInt64;
using i8 = sbyte;
using i16 = System.Int16;
using i32 = System.Int32;
using i64 = System.Int64;

static class mw {
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	public static u64 b2u(bool b) => Unsafe.As<bool, u8>(ref b);
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	public static i32 b2i(bool b) => Unsafe.As<bool, u8>(ref b);
}

unsafe readonly struct bitmap(u64* w) {
	public bool this[u32 i] {
		get => (w[i >>6] >>(i32)(i &63) &1) !=0;
		set => w[i >>6] =w[i >>6] &~(1UL <<(i32)(i &63)) |mw.b2u(value) <<(i32)(i &63);
	}
}

static unsafe class Day06 {
	/* insert v into u area; unless already present */
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	static void add_edge(i32* adj, i32* deg, i32 u, i32 v) {
		i32 row =u <<2, tmp_deg =deg[u], /* <NR># happy with this formatting */
		at =row +Math.Min(tmp_deg, 3), /* row = first slot of u; at = write slot (clamped); if v is duplicate dup =-1 */
		dup =-(mw.b2i(adj[row] ==v) |mw.b2i(adj[row +1] ==v) |mw.b2i(adj[row +2] ==v) |mw.b2i(adj[row +3] ==v));

		adj[at] =adj[at] &dup |v &~dup; deg[u] =tmp_deg +1 +dup; /* keep the old value on tmp, otherwise str v */
	}

	/* lowest slot prio */
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	static i32 next_border(i32 *slots, i32 *deg, bitmap seen) {
		i32 r =0; /* node id */
		for (i32 k =3; k >=0; k--) {
			i32 n =slots[k];
			r ^=(r ^n) &-(1 -mw.b2i(seen[(u32)n]) &mw.b2i(deg[n] <4));
		} /* take n if unseen and on the border; else r */
		return r;
	}

	/* interior node is a neighbour of a_slots and b_slots */
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	static i32 interior_node(i32 *a_slots, i32 *b_slots, bitmap seen) {
		i32 r =0; /* result node */
		for (i32 k =0; k <4; k++) {
			i32 n =a_slots[k];
			/* 1 if n is also a neighbour of b */
			i32 in_b =mw.b2i(n ==b_slots[0]) |mw.b2i(n ==b_slots[1]) |mw.b2i(n ==b_slots[2]) |mw.b2i(n ==b_slots[3]);
			r |=n &-(in_b &1 -mw.b2i(seen[(u32)n])); /* keeping n if shared + unseen */
		}
		return r;
	}

	static void Main() {
		/* parse node nums -> ids */
		Dictionary<i32, i32> ids = new(); /* node number -> id */
		List<i32> edge_list = new(); /* (a,b) pairs */
		i32 get_id(i32 v) => ids.TryGetValue(v, out i32 i) ? i : ids[v] =ids.Count;

		foreach (string line in File.ReadLines("day_6.txt")) {
			i32[] n =Array.ConvertAll(line.Split('-', ','), i32.Parse);
			i32 src =get_id(n[0]);
			for (i32 k =1; k <n.Length; k++) {
				edge_list.Add(src);
				edge_list.Add(get_id(n[k]));
			} /* 1 edge / target */
		}

		i32[] names =new i32[ids.Count]; /* id -> node number */
		foreach (KeyValuePair<i32,i32> entry in ids) names[entry.Value] =entry.Key; /* invert */
		/* <NR># probs should just use var atp*/

		i32 //:
			node_count = names.Length,
			p_node_count = node_count +1,
			side =(i32)Math.Round(Math.Sqrt(node_count)),
			last = side -1;
		i32 *//:
			adj =stackalloc i32[p_node_count *4],
			deg =stackalloc i32[p_node_count],
			pos = stackalloc i32[p_node_count],
			grid = stackalloc i32[node_count];
		u64 *bm =stackalloc u64[node_count +64 >>6]; /* bitmap call-prov */
		bitmap seen = new(bm);
		new Span<i32>(adj, p_node_count *4).Fill(node_count); /* every slot init as senti */
		deg[node_count] =4;
		seen[(u32)node_count] =true;

		for (i32 i =0; i <edge_list.Count; i++) /* gonna 2 line this smth*/
			add_edge(adj, deg, edge_list[i], edge_list[i ^1]); /* i^1 is pair partner */

		i32 cur = 0;
		/* border walk */
		for (i32 i =node_count -1; i >=0; i--)
			cur ^=(cur ^i) &-mw.b2i(deg[i] ==2); /* find lowest node with a corner */
		i32 cell =0, dx =0, dy =-1; /* first corner turns to (1,0) */

		for (i32 step =0; step <4 *last; step++) { /* border side x side grid has 4*(side-1) nodes */
			grid[cell] =cur; pos[cur] =cell;
			   seen[(u32)cur] =true;

			   i32 turn =-mw.b2i(deg[cur] ==2), tmp_dx = dx; /* turn =-1 on corner; old_dx for the swap */
			   dx =dx &~turn |-dy &turn;
			   dy =dy &~turn |tmp_dx &turn; /* (dx,dy) =(-dy,dx) : left turn */
			   cell +=dy *side +dx; cur =next_border(adj +(cur <<2), deg, seen); /* move cursor cell + get border node */
		}
		/* left and below always placed */
		for (i32 y =1; y <last; y++) for (i32 x = 1; x <last; x++) {
			i32 q =y *side +x;
			/* node =unseen neighbour of -x and -y */
			i32 node =interior_node(adj +(grid[q -1] <<2), adj +(grid[q -side] <<2), seen);
			grid[q] =node; pos[node] =q;
			seen[(u32)node] =true;
		}

		/* convert node position in the reconstructed grid */
		i32 cell_1 =pos[ids[1]], cell_2 =pos[ids[2]], cell_3 =pos[ids[3]], cell_q =pos[ids[2026]];
		i32 //: /* <NR># 𓆉 <- turtle says "funky formating" */
			u_x =cell_2 %side -cell_1 %side, u_y =cell_2 /side -cell_1 /side, /* 1 -> 2 */ // GVAs
			v_x =cell_3 %side -cell_1 %side, v_y =cell_3 /side -cell_1 /side, /* 1 -> 3 */
			w_x =cell_q %side -cell_1 %side, w_y =cell_q /side -cell_1 /side, /* 1 -> target */
			det =u_x *v_y -u_y *v_x, /* 2x2 determinant of (u, v) */
			n_u =w_x *v_y -w_y *v_x, n_v =u_x *w_y -u_y *w_x; /* k_u = n_u/val, k_v = n_v/val */
			/* <NR># cramer's rule https://en.wikipedia.org/wiki/Cramer%27s_rule */
		/* <NR># this is some good stuff */

		Console.WriteLine //:
			($"day_6\nPart 1 : {names[grid[last /2 *side +last /2]]}" +
			$"\nPart 2 : {Math.Round(47 +(-18 *n_u +9 *n_v) /(float)det)},{Math.Round(30 +(29 *n_u +5 *n_v) /(float)det)}");
		/* Q1 + (n_u*(Q2-Q1) + n_v*(Q3-Q1)) / val */
	}
}
```

</details>

[↑ Back to index](#index)
