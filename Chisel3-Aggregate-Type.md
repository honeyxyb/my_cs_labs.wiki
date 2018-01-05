1.	Bundle
    eg:	
        class MyBundle extends Bundle {
        val a = Bool()
        val b = UIint(32.W)
    }
    val my_bundle = new MyBundle()
    Using:
    val bundleVal = my_bundle.a
    my_bundle.a := Bool(true)
    
2.	Vec
    Notes:	indexable vector of Data types
    val myVec = Vec(elts:Iterable[Data])
Ports
class Decoupled extends Bundle {
  val ready = Output(Bool())
  val data  = Input(UInt(32.W))
  val valid = Input(Bool())
}
