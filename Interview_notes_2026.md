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
	input:
		 num = {1, -2, 4, 0, 5, -3};
		 int targetValue = -2;
      output: 
		 (1 ,  -3)
		 (-2 ,  0)	 
--------------------------------------------------------
   public static void findAllPairSumEqualsTargetValue(int[] a,int targetValue){
        boolean found= IntStream.range(0,a.length).boxed()
                .flatMap(
                        i->IntStream.range(i+1,a.length)
                                .mapToObj(j->new int[]{a[i],a[j]})

                ).filter(pair->pair[0]+pair[1]==targetValue)
                .findFirst()
                .map((pair)->{
                            System.out.println("First pair: "+pair[0]+"   ,    "+pair[1]);
                            return true;
                        }
                ).orElse(false);
        if(!found){
            System.out.println("No Pair Found");
        }
    }	
                   
--------------------------------------------------------


 	

----------------------Program(003)----------------------	
                   
--------------------------------------------------------



----------------------Program(004)----------------------	
                   
--------------------------------------------------------






	
	
	
	
	
	
	
	
}


}