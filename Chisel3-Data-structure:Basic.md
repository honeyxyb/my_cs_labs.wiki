Basic Data Types
1. Bool()	type, boolean value
    true.B	literal value
    false.B	literal value
2. UInt
    UInt(32.W)	type 32 bits unsigned
    UInt()		type, width inferred
    77.U or "hdead".U unsigned literals
    1.U(16.W)	literal with forced width
    
    1.U    //decimal 1 bit lit from Scala Int
    "ha".U //hex 4 bit lit from string
    "o12".U //octal 4 bit lit from string
    "b1010".u //binary 4 bit lit from string
    
3.	SInt
    SInt() or SInt(64.W)	like UInt
    -3.S or "h-44".S 	signed literals
    3.S(2.W)	signed 2 bits width value
    
    
4. 	Bits,UInt,SInt Casts
    UInt -> SInt
5.  Wires
    hardware nodes to which one can assign values or connect to other nodes
    
    eg:
    val myNode = Wire(Uint(8.W))
    when (isReady) {
        myNode := 255.U
    } .otherwise {
        myNode := 0.U
    }
        
    
    when () {
        } .elsewhen () {
    } .otherwise {
    }
    
    Note that the last connection to a Wire takes effect.