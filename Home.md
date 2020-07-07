Welcome to the interval-py wiki!

The following example shows how to create a custom float type for working with road segments

GIS softwares typically create a linear 'measure' ('start_distance' and 'end_distance') field for each LineSegments that make up the whole road. This measure starts at zero at the beining of a road and increments with road length. This default measure is known as 'True Distance'. However an arbitrary measure known as 'SLK' (Straight Line Kilometre) may be assigned to each LineSegment of a road. This may be because over time roads are lengthened or shortened due to modifications and it is desirable that SLK's remain the same for the majority of the length of the road.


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