TestHarness.java has a main method which each developer can leverage to run their own tests.

Each developer can feel free to do whatever they so desire within main.  Just be sure you don't have anything important in here or better yet, don't check your individual version in.  *DO CHECKIN YOUR TEST CLASSES THOUGH*


Example:

package agilenlp.TestHarness;


public class TestHarness {

    public static void main(String[] args) {

        //feel free to write your own test harness and run it from here

        TestDataLoader.run();

    }    

}
