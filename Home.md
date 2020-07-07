Welcome to the interval-py wiki!

The following example shows how to create a custom float type for working with road segments

Roads in a GeoDatabase are represented by a number of rows, each row containing a 'LineString' geometry.

For each row, GIS software can create a linear measure fields ('start_distance' and 'end_distance'). This measure starts at zero at the beginning of a road and increments with road length. This default measure is known as 'True Distance'.

However an arbitrary measure known as 'SLK' (Straight Line Kilometre) may be assigned to each row of the GeoDatabase also of a road. 

To deal with road intervals where the start_true and end_true are of interest at the same time as start_slk and end_slk
Very tricky bits of code tend to crop up.
to deal with this problem we can define a custom float class that carries both 'true' and 'slk' information as if it was a single floating point number.

the class below cab be used to initialize the interval class: instead of `Interval(start:float, end:float)` we can do `Interval(start:Slk_True,end:Slk_True)` end:Slk_True)


```python
from __future__ import annotations


class Slk_True:
	def __init__(self, slk: float, true: float):
		self.slk: float = slk
		self.true: float = true

	def __sub__(self, other: Slk_True):
		return Slk_True(self.slk - other.slk, self.true - other.true)
	
	def __mul__(self, other: float) -> Slk_True:
		try:
			return Slk_True(self.slk * other, self.true * other)
		except TypeError:
			return NotImplemented
	
	def __add__(self, other: Slk_True):
		return Slk_True(self.slk + other.slk, self.true + other.true)
	
	def __repr__(self):
		return f"<slk:{self.slk:6.2f} true:{self.true:6.2f}>"
	
	def __format__(self, format_spec):
		format_string = f"<slk:{{:{format_spec}}} true:{{:{format_spec}}}>"
		return format_string.format(self.slk, self.true)
	
	def __getitem__(self, item):
		if item == "slk":
			return self.slk
		if item == "true":
			return self.true
		else:
			raise IndexError(f"Slk_True does not have item {item}, only ['true'] and ['slk'] are valid")
		
	def __float__(self):
		return float(self.true)
	
	def __le__(self, other):
		return self.true <= float(other)
	
	def __ge__(self, other):
		return self.true >= float(other)
	
	def __lt__(self, other):
		return self.true < float(other)
	
	def __gt__(self, other):
		return self.true > float(other)
	
	# The following two overloads mean that identity checks must be done with the 'is' keyword rather than ==
	def __eq__(self, other):
		return self.true == float(other)
	
	def __ne__(self, other):
		return self.true != float(other)
```