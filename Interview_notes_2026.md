Welcome to the interview_notes wiki!

public class ProgramsList_2026 {
    public static void main(String[] args) {
        
    }

    public static void groutAgargramWords(){
        List<String> someList = Arrays.asList(
                "bad", "app", "sad", "mad", "dab", "pge", "bda", "ppa", "das", "dba"
        );        
       
       /* //outpup: 
		app  : [app, ppa]
		ads  : [sad, das]
		abd  : [bad, dab, bda, dba]
		adm  : [mad]
		egp  : [pge]
       */


      Map<String,List<String>>  anagramGroups= 
               someList.stream().collect(Collectors.groupingBy((word)->{
               char[] arr=word.toCharArray();
               Arrays.sort(arr);
               return new String(arr);
        }));

       anagramGroups.forEach((k,v)->{
            System.out.println(k+"  : "+v);
        });
    }
}