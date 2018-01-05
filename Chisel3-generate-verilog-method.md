object gen_verilog{
  def main(args:Array[String]): Unit = {
        chisel3.Driver.execute(Array[String](),() => new sync_fifo(32,1024))
        chisel3.Driver.execute(Array[String](),() => new vec_queue(32,1024))
        chisel3.Driver.execute(Array[String](),() => new FullAdder())
        chisel3.Driver.execute(Array[String](),() => new Adder(32))
}
}

