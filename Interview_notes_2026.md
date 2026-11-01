Welcome to the interview_notes wiki!

public class ProgramsList_2026 {
    public static void main(String[] args) {
        
    }

}

public static void groutAgargramWords(){
  
----------------------Program(001)----------------------                  
					
	input = {"bad", "app", "sad", "mad", "dab", "pge", "bda", "ppa", "das", "dba"}
    outpup: 
			app  : [app, ppa]
			ads  : [sad, das]
			abd  : [bad, dab, bda, dba]
			adm  : [mad]
			egp  : [pge]
  
--------------------------------------------------------
   List<String> someList = 
		   Arrays.asList
		   ("bad", "app", "sad", "mad", "dab", "pge", "bda", "ppa", "das", "dba"); 
      
    Map<String,List<String>>  anagramGroups= 
           someList.stream().collect(Collectors.groupingBy((word)->{
           char[] arr=word.toCharArray();
           Arrays.sort(arr);
           return new String(arr);
    }));

   anagramGroups.forEach((k,v)->{
        System.out.println(k+"  : "+v);
    });
	
	
----------------------Program(002)----------------------	
                   
--------------------------------------------------------


 	

----------------------Program(003)----------------------	
                   
--------------------------------------------------------



----------------------Program(004)----------------------	
                   
--------------------------------------------------------






	
	
	
	
	
	
	
	
}


}