Welcome to the interview_notes wiki!

public class ProgramsList_2026 {
    public static void main(String[] args) {
        
    }

    public static void groutAgargramWords(){
        List<String> someList = Arrays.asList(
                "bad", "app", "sad", "mad", "dab", "pge", "bda", "ppa", "das", "dba"
        );


      Map<String,List<String>>  anagramGroups= 
               someList.stream().collect(Collectors.groupingBy((word)->{
               char[] arr=word.toCharArray();
               Arrays.sort(arr);
               return new String(arr);
        }));

      List<List<String>> listOfAnagrams=new ArrayList<>(anagramGroups.values());
        System.out.println(listOfAnagrams);



    }
}