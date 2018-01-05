Standard Library: Function Blocks
1.  Stateless
    PopCount(in:Bits/Seq[Bool]):UInt    Returns number of hot(=1) bits in in
    Reverse(in:UInt): UInt              Reverses the bit order of in
    UInttoOH(in:UInt,[width:Int]):Bits  Returns the one-hot encoding of in
                                        width(optional , else inferred) output width
    OHToUInt
    Counter(n:Int):UInt             
        .inc()                          bumps counter returning true when n reached
        .value                          return current value
    PriorityEncoder(in:Bits/Iterable[Bool]):UInt
                                        returns the position the least significant 1 in in
    PriorityEncoderOH(in:Bits): UInt    Returns the position of the hot bit in in
    Mux1H(in:Iterable[(Data,Bool]):Data])
    Mux1H(sel:Bits/Iterable[(Data,Bool], in:Iterable[Data]):Data])
    PrioryMux(in:Iterable[Bool],in:Iterable[Bits]):Bits 
                                        A mux tree with either a one-hot select or multiple slects (where the first inputs are prioritized) 
                                        in iterable of combined input and slect(Bool,Bits) tuples or just mux input Bits
                                        sel select signals or bitvector, one per input
                                        
2.  Stateful:
    LFSR16([increment:Bool]):UInt   16 bit LFSR(to generate pseudorandom numbers) increment (optional,default True) shift on next clock
    ShiftRegister(in:Data, n:Int,[en:Bool]):Data Shift register, returns n-cycle delayed input in en(optional,default True) enable
    
3.  Interfaces
    DecoupledIO             a Bunble with a ready-valid interface Constructor:
        Decoupled(gen:Data)
        Interface:
            (in)    .ready 
            (out)   .valid
            (out)   .bits
            
    ValidIO                 a Bundle with a valid interface
        Valid(gen:Data)
        Interface:
            (out)   .valid
            (out)   .bits
            
4.  Queue               a Module providing a hardware queue
    Queue(enq:DecoupledIO,entries:Int)
        enq         DecoupledIO source for the queue
        entries     size of queue
        
    Interface
        .io.enq
        .io.deq
        .io.count   UInt count of elements in the queue
        
    eg:
        class sFifo(w:Int,n:Int) extends Module {
                val io = IO(new Bundle {
                        val in = Decoupled(UInt(w.W)).flip
                        val out = Decoupled(UInt(w.W))
                        val count = Output(log2Ceil(n+1).U)
                })
                
                val q = Module(new Queue(UInt(w.W),n))
                q.io.enq <> io.in
                io.out <> q.io.deq
                io.count := q.io.count
        
        
        }
        
        
5.  Pipe                a Module delaying input data
    Pipe(enqValid:Bool, enqBits:Data,[latency:Int])
    Pipe(enq:ValidIO,[latency:Int])
        enqValid    input data, valid component
        enqBits     input data, data component
        enq         input data ValidIO
        latency     (optional,default 1)cycles to delay data by
    
        Interface:
            .io.enq
            .io.deq
            
    eg:
        class myPipe(w:Int,n:Int) extends Module {
                val io = IO(new Bundle {
                    val in = ValidIO(UInt(w.W)).flip
                    val out = ValidIO(UInt(w.W))
                })
                
                val p = Module(new Pipe(UInt(w.W),n))
                p.io.enq <> io.in
                io.out <> p.io.deq
        }
    
6.  Arbiters        Modules connecting multiple producers to one consumers
    Arbiter prioritizes lower producers
    RRArbiter runs in round-robin order
    
    Arbiter(gen:Data, n:Int)
        gen     Data type
        n       number of producers
        
        Interface:
            .io.in          Vec of DecoupledIO inputs(flipped)
            .io.out         DecoupledIO output
            .io.chosen      UInt input index on .io.out, does no imply output is valid