The Vec Class
1. Allows to create an indexable vector in Chisel which can be filled with 
   any expression that returns a chisel data type.
2. General syntax
   val myVec = Vec(Seq.fill(<number of elements>) { <data type> })
   examples:
   a. val ufix5_vec10 := Vec(Seq.fill(10) {UInt(5.W)})

   b. define a register of vector
      val reg_vec32 = Reg(Vec(Seq.fill(32) {UInt()}))
          reg_vec32(0) := 0.U
       val reg5 = reg_vec(5)

   c. when instantiating a vector of module , use the io bundle for TYPE  

   val FullAdders = Vec(Seq.fill(16) {Module(new FullAdder()).io})
      modules are instantiated in a Vec class will allow us to iterate through
each module when assigning the ports to each.

   d. Instantiate a parametrized module

   val adder4 = Module(new Adder(4))
   or 
   val adder4 = Module(new Adder(n = 4))

Suppose you have a parametrized FIFO module with the following module definition:

class FIFO(width: Int, depth: Int) extends Module {...}

You can explicitly specify the parameter values in any order:

val fifo1 = Module(new FIFO(16, 32))
val fifo2 = Module(new FIFO(width = 16, depth = 32))
val fifo3 = Module(new FIFO(depth = 32, width = 16))


3. Vec Shift Reg
  val initValues = Seq.fill(4) { 0.U(8.W) }
  val delays = RegInit(Vec(initValues))

