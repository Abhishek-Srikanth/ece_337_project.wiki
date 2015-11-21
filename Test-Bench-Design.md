# Test Bench Design

## Using Tasks
Tasks are similar to using functions.
A task, one defined can be called multiple times.

An example of a task picked from http://www.asic-world.com/systemverilog/task_function1.html is:
```
module task_intro ();

initial begin
  #1 doInit(4,5);
  #1 doInit(9,6);
  #1 $finish;
end

task doInit (input bit [3:0] count, delay); 
  automatic reg [7:0] a;
  if (count > 5) begin
    $display ("@%g Returning from task", $time);
    return;
  end
  #(delay) $display ("@%g Value passed is %d", $time, count);
endtask

endmodule
```