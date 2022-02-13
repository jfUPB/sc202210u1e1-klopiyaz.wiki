# Welcome to the sc202210u1e1-klopiyaz wiki!

int R0 = 8192;         @0, D=M, @8192, D=A, @0, M=D      
int R1 = 8192;         @1, D=M, @8192, D=A, @1, M=D      
int R16 = R0;                      (INICIO)
int R17 = 16384;       @24576, D=M             @70                D=D-A           
int i;
                
      
for(int i= R0; i > 0; i--)             @LOOP, D;JEQ, @24576, D=M 
{     
   i = 70;  
   i = i -70;   
   if(i == 0)
   {
     R17 = R17 + 1;
     R16 = R16 - 1;
     i = -1;
   }
   else
   {


   }   
}
    

i = 67;
                            
for(int i = R1; i > 0; i--)
{
   i = 67;  
   i = i - 67;   
   if(i == 0)
   {
     R17 = R17 + 1;
     R16 = R16 - 1;
     i = 0;
   }
   else
   {
     

   }

}            
                        @67             
                        D=D-A           
                        @LOOP3         
                        D;JEQ           
                        @INICIO         
                        D;JNE          
                          (LOOP)
                        @0         
                        D=M        
                        @16         
                        M=D             
                        @16384     
                        D=A        
                        @17         
                        M=D        
                          (LOOP2)
                        @17        
                        A=M        
                        M=-1       
                        @17        
                        D=M        
                        @1         
                        D=D+A      
                        @17        
                        M=D        
                        @16        
                        MD=M-1     
                        @LOOP2     
                        D;JGT      
                        @INICIO    
                        0;JEQ      
                          (LOOP3)
                        @1         
                        D=M        
                        @16        
                        M=D        
                        @16384     
                        D=A        
                        @17        
                        M=D        
                          (LOOP4)          
                        @17       
                        A=M       
                        M=0        
                        @17        
                        D=M        
                        @1         
                        D=D+A      
                        @17        
                        M=D        
                        @16        
                        MD=M-1     
                        @LOOP4     
                        D;JGT      
                        @INICIO    
                        0;JEQ 