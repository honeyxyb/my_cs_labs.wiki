BlackBoxes :    used to instantiate externally defined modules
1. BlackBox has no implicit clock and reset, ports declared in the IO Bundle will be
   generated with the requested name
   
2. Parameterization: experimental feature and is subject to API change
For example, consider instantiating a Xilinx differential clock buffer (IBUFDS) in a Chisel design:
import chisel3._
import chisel3.experimental._ // To enable experimental features
class IBUFDS extends BlackBox(Map("DIFF_TERM" -> "TRUE",
                                  "IOSTANDARD" -> "DEFAULT")) {
  val io = IO(new Bundle {
    val O = Output(Clock())
    val I = Input(Clock())
    val IB = Input(Clock())
  })
}
In the Chisel-generated Verilog code, IBUFDS will be instantiated as:
IBUFDS #(.DIFF_TERM("TRUE"), .IOSTANDARD("DEFAULT")) ibufds (
  .IB(ibufds_IB),
  .I(ibufds_I),
  .O(ibufds_O)
);
Blackboxes with Verilog in a Resource file
    1. deliver the verilog snippet to the backend simulator
    2. with HasBlackBoxResource
    3. setResource("/real_math.v")
    4. src/main/resources/real_math.v
Blackboxes with in-line verilog
It is also possible to place this verilog directly in the scala source. Instead of HasBlackBoxResource use HasBlackBoxInline and instead of setResource use setInline. The code will look like this.
class BlackBoxRealAdd extends BlackBox with HasBlackBoxResource {
  val io = IO(new Bundle() {
    val in1 = Input(UInt(64.W))
    val in2 = Input(UInt(64.W))
    val out = Output(UInt(64.W))
  })
  setInline("BlackBoxRealAdd.v",
    s"""
      |module BlackBoxRealAdd(
      |    input  [15:0] in1,
      |    input  [15:0] in2,
      |    output [15:0] out
      |);
      |always @* begin
      |  out <= $realtobits($bitstoreal(in1) + $bitstoreal(in2));
      |end
      |endmodule
    """.stripMargin)
}
This technique will copy the inline verilog into the target directory under the name BlackBoxRealAdd.v
