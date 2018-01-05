State Elements
1.	Register
    val my_reg = Reg(UInt(32.W))
             RegInit(7.U(32.W))
             RegNext(next_val)
             RegEnable(next,enable)
    Updating on next clock:
    my_reg := next_val
    
    Counter:
    def counter(max: UInt) = {
    val x = RegInit(0.asUInt(max.getWidth))
    x := Mux(x === max, 0.U, x + 1.U)
    x
    }
    
    //Rising edge detector:
    def risingedge(x: Bool) = x && !RegNext(x)
    
    // Produce pulse every n cycles.
    def pulse(n: UInt) = counter(n - 1.U) === 0.U
    // Flip internal state when input true.
    def toggle(p: Bool) = {
    val x = RegInit(false.B)
    x := Mux(p, !x, x)
    x
    }
    // Square wave of a given period.
    def squareWave(period: UInt) = toggle(pulse(period/2))
    
2. 	Read-Write Memory
    val mem = SyncReadMem(depth,UInt(log2Ceil(depth).W)
    write:
    mem(io.Addr) := io.wData 
    Read:
    io.rData := mem(io.Addr)
    Or:
    mem.write(addr,dataIn)
    dataOut: = mem.read(addr,enable) 	
    Asynchronous-read version, using Mem
    Support write masks for subword writes
    eg:
    val ram = Mem(256, UInt(32.W))
    when (wen) { ram.write(waddr, wdata, wmask) }
3.	ROM
    Read-only memories with a Vec
    eg1:
    val m = Vec(Array(1.U,2.U,4.U,8.U))
    val r = m(COUNTER(m.length.U))
    eg1:
    sine lookup table using a ROM as follows:
        def sinTable(amp: Double, n: Int) = {
        val times = 
           (0 until n).map(i => (i*2*Pi)/(n.toDouble-1) - Pi)
        val inits = 
           times.map(t => round(amp * sin(t)).asSInt(32.W))
        Vec(inits)
        }
        def sinWave(amp: Double, n: Int) = 
                sinTable(amp, n)(counter(n.U))
Module
1. subclass Module with elements, code
    eg:
    class Accum(width:Int) extends Module {
    val io = IO(new Bundle {
        val in = Input(UInt(width.W))
        val out= Output(UInt(width.W))
    })
    val sum = new Reg(UInt())
    sum := sum +io.in
    io.out := sum
    }
    val my_module = Module(new Accum(32))	
    my_module.io.in := some_data
    val sum := my_module.io.out
