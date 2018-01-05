The Vec Class
1. Allows to create an indexable vector in Chisel which can be filled with 
   any expression that returns a chisel data type.
2. General syntax
val myVec = Vec(Seq.fill(<number of elements>) { <data type> })