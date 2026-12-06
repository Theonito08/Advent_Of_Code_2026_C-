# Advent-Of-Code-2026-C-
my advent of code solutions for 2026 writen in c#
## Day 5
```c#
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
	public bool this[u32 i] {// bitmap over a call-prov stackalloc u64; bl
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
		string[] t = "[*9] [7] [0->2] [*6] [9] [oct] [bksp] [1->9] [/3]".Split(' ');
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
