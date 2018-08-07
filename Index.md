Oracle

``  select distinct 
``   ai.index_name             index_name, 
``   case ai.uniqueness 
``     when 'UNIQUE' then 't' 
``     else               'f' 
``   end                       is_unique,  
``   case ac.constraint_type  
``     when 'P'      then 't' 
``     else               'f' 
``   end                       is_primary, 
``   case ai.index_type       
``     when 'FUNCTION-BASED NORMAL' then 't' 
``     else                              'f' 
``   end                       is_functional, 
``   case ai.status 
``     when  'VALID'  then 'VALID'   
``     else                'INVALID' 
``   end status    
`` from 
``   all_indexes      ai,  
``   all_ind_columns  aic, 
``   all_constraints  ac   
`` where 
``   ai.owner = 'SCHEMA NAME' 
``   and 
``   ai.table_name = 'TABLE NAME' 
``   and 
``   ai.owner = aic.index_owner 
``   and 
``   ai.table_name = aic.table_name 
``   and 
``   ai.index_name = aic.index_name 
``   and 
``   ai.owner = ac.owner(+) 
``   and 
``   ai.index_name = ac.constraint_name(+) 
``  order by ai.index_name;
