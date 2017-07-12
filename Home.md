package com.z;

import org.junit.Test;
import org.omg.CORBA.StringHolder;

import static junit.framework.TestCase.assertEquals;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;


/**
 * Created by 10219325 on 2017/7/11.
 */
public class GuessNumberTest {

    class Random {
        RandomNumberI ramdomNumberI;

        Random() {

        }

        Random(RandomNumberI randomNumberI) {
            this.ramdomNumberI = randomNumberI;
        }

        public String requirRandomNumber() {
            String str = "";
            for (int i = 0; i < 4; i++) {
                str += ramdomNumberI.get();
            }
            return str;
        }

        public int get() {
            return 1;
        }

    }


    @Test
    public void test0A0B() {
        RandomNumberI randomNumberI = mock(RandomNumberI.class);
        Random random = new Random(randomNumberI);
        when(random.get()).thenReturn(1).thenReturn(1).thenReturn(1).thenReturn(1);
        GuessNumber guessNumber = new GuessNumber();
        String input = "1234";
        assertEquals("1A0B", guessNumber.guess(randomNumberI.requrRandomNumber), input);
    }


}




package com.z;
import java.util.HashSet;

/**
 * Created by 10219325 on 2017/7/11.
 */
public class GuessNumber {
    int numa = 0;
    int numb = 0;

    public String guess(String str,String randomno) {
        int randomNumber = Integer.parseInt(randomno);
        int input = Integer.parseInt(str);
        return get_numab(randomNumber, input);
    }

    public String get_numab(int result, int num) {
        String s_result = "" + result;
        String s_num = "" + num;
        HashSet hashSet = new HashSet();
        for (int i = 0; i < s_result.length(); i++) {
            hashSet.add(s_result.charAt(i));
        }
        for (int i = 0; i < s_num.length(); i++) {
            if (s_num.charAt(i) == s_result.charAt(i)) {
                numa++;
            } else if (hashSet.contains(s_num.charAt(i))) {
                numb++;
            } else continue;
        }
        return numa+"A"+numb+"B";
    }

}



