The following is an example class defines a method `f` that invokes the planning and computation of an independent subtask `[ A | a -> b ]` on the context class `A`.

    import static java.util.Arrays.*;
    import static java.lang.System.*;
    
    public class D {
        /*@ specification D {
    		int a, b;
    		a = 1;
    		a -> b {f};
        }@*/
    
    	public int f(int a) {
    		String contextClassName = "A";
    		String[] inputs = new String[] {"a"};
    		String[] outputs = new String[] {"b"};
    		Object[] values1 = new Object[] {a + 7};
    		Object[] values2 = new Object[] {a + 41};
    
    		Object[] result1 = ProgramContext.computeModel(
    			contextClassName, inputs, outputs, values1);
    
    		// Plans are cached, so re-computing with new values
    		// causes little overhead.
    		Object[] result2 = ProgramContext.computeModel(
    			contextClassName, inputs, outputs, values2);
    
    		out.println(deepToString(result1) + ", " +
    			deepToString(result2));
    
    		return (Integer) result1[0] + (Integer) result2[0];
    	}
    }

The class `A` is defined in the package and contains the following trivial specification:

    public class A {
        /*@ specification A {
          int a, b;
          a = b;
        } @*/
    }

To try this example out, first, write the specification of class `A` into file `A.java` in a package directory (any package is suitable). Second, load the package in Scheme Editor, open the specification window and replace the contents with the definition of class `D` listed above. Finally, push _Compute all_ and _Compile & Run_ in the specification window. The results panel should show:

    ----------- Found Vars -----------
    a = 1
    b = 50
    ----------------------------------
