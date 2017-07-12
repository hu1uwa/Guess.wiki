package cn.com.zte;

import org.junit.Test;

import static junit.framework.TestCase.assertEquals;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;


/**
 * Created by 10219325 on 2017/7/11.
 */
public class GuessNumberTest {

    public String getRandomNumber(){

        return "";
    }


    @Test
    public void test0A0B(){
        GuessNumberTest guessNumberTest = mock(GuessNumberTest.class);
        when(guessNumberTest.getRandomNumber()).thenReturn("1234");
        GuessNumber guessNumber = new GuessNumber();
        String input = "1234";
        assertEquals("4A0B",guessNumber.guess(guessNumberTest.getRandomNumber(),input));
    }


}





package cn.com.zte;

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

