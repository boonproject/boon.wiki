# BBON Specification

All types are expressed in Big Endian Format. 
The specification is designed to be easy to parse and easy to understand.
Some size optimizations were given up for ease of use.

BBON has the following basic data encodings:


* Type     - Type enum / or partial 8 bit number
* Octet    - 8 bit number             -128 and a maximum value of 127 (inclusive)
* UInt     - 16 bit unsigned number    0 to 65,535 inclusive
* Int      - Signed 32 bit number      32-bit signed two's complement integer
* Number   - Variable size and Variable precision number - all numbers and all sizes can be expressed
* String   - UTF-8 encoded string with size
* Array    - Uniform List of data values with starting size
* Stream   - Uniform List of data values with last flag and chunk size
* Pair     - Key value pair
* List     - Non Uniform List of data value starting with size

There are only 10 main data encoding types. 

UINT is a UINT16, and INT is a an INT32. 

There is not UINT8, INT8, UINT16, INT16, UNIT32, INT32, UINT64, INT64 etc.

There is also no Char, Short, Long, etc.

Java and C# Mappings:

* Type     - Type enum or byte or boolean
* Octet    - Byte 
* UInt     - char or int
* Int      - int
* Number   - long, float, double, BigInteger, BigDecimal, etc.
* String   - String, StringBuilder, StringBuffer, CharBuffer, etc.
* Array    - primitive arrays, String arrays, Maps, Objects
* Stream   - primitive arrays, String arrays, Maps, Objects
* Pair     - Map Key/Value pairs, Object properties
* List     - List of objects or an object

 

There is no concept of Map or Object, but one could use the above constructs to map Objects and Maps.
I List of Pairs is an object of sorts or a map.

This specification does not define language mappings just data expressed on the wire and type annotations for the data. From this, one could build more complicated mappings. 


## Type Annotations
* 1  - Octet
* 2  - Int
* 3  - String
* 4  - Octet Array
* 5  - UInt Array
* 6  - Int Array
* 7  - Number Array
* 8  - String Array 
* 9  - Octet Stream
* 10 - UInt Stream
* 11 - Int Stream
* 12 - Number Stream
* 13 - String Stream
* 14 - Pair   STRING : ENCODED VALUE
* 15 - Pair   INT    : ENCODED VALUE
* 16 - Array of Pair STRING VAL
* 17 - Array of Pair INT VAL
* 18 - List


To encode a Type enum, you do this:

```
-127 + TYPE_ENUM = ON_THE_WIRE_ENCODING_OF_TYPE_ENUM
```



## Type

All values are preceded by their type unless their value is contained in the type.

0 is special it means NULL, 0 and FALSE.
0 is both a value and a type enum. Except you do not have to encode 0 like you do the other type enums.

Any value in a byte that is part of a TYPE_ENUM that is greater than -101 is that value.
-127 through -101 are reserved for type enumeration data.


## Type Annotations

```
 Enum   Name            On the Wire value
* 1  - Octet                                 -126
* 2  - Int                                   -125
* 3  - String                                -124
* 4  - Octet Array                           -123
* 5  - UInt Array                            -122
* 6  - Int Array                             -121
* 7  - Number Array                          -120
* 8  - String Array                          -119
* 9  - Octet Stream                          -118
* 10 - UInt Stream                           -117
* 11 - Int Stream                            -116
* 12 - Number Stream                         -115
* 13 - String Stream                         -114
* 14 - Pair   STRING : ENCODED VALUE         -113
* 15 - Pair   INT    : ENCODED VALUE         -112
* 16 - Array of Pair STRING VAL              -111
* 17 - Array of Pair INT VAL                 -110
* 18 - List                                  -109
*                 RESERVED                   -108
*                 RESERVED                   -107
*                 RESERVED                   -106
*                 RESERVED                   -105
*                 RESERVED                   -103
*                 RESERVED                   -102
*                 RESERVED                   -101
*  > -101 to 0         Actual int value
*  0 means INT value 0, NULL, and FALSE 
*  1 means INT value 1, and TRUE
* > 1 is actual INT VALUE
```

A Type can store more than half of the INT values of an OCTET




## String

TYPE_STRING -> SIZE -> STRING DATA -> END

```
Location         Description                    Contents
byte 0:          SIZE 0                         Unsigned two byte int
byte 1:          SIZE 1
byte 2:          STRING DATA                    String encoded as UTF-8
byte N:          STRING DATA                    String encoded as UTF-8 
```

Strings can hold up to 65,534 UTF-8 encoded characters
If SIZE is equal to 65,535, it means that the next String is considered part of this String

65,535 is considered MORE_LEFT

A string larger that 65,534 would be encoded as follows:

TYPE_STRING -> MORE_LEFT -> STRING DATA -> SIZE -> STRING DATA

Size is a UINT value.



## Number

The NUMBER format is similar to database formats DECIMAL and NUMERIC or Java's BigDecimal. 
NUMBER is important to preserve exact precision, for example with monetary data. 


TYPE_NUMBER -> PRECISION -> SCALE -> BYTES -> END

NUMBER is stored in binary format.  The number is a byte array containing the two's-complement binary representation of an integer. PRECISION determines the size of the array. SCALE determines where to put the decimal point.

PRECISION and SCALE are both UINT values. 


