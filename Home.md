# Example Queries

## 🟢 Extension-Independent Tools (Always Available)

### **get_server_info**

- "Show PostgreSQL server version and extension status"

<img width="1163" height="687" alt="image" src="https://github.com/user-attachments/assets/127c7ec3-3849-4835-ade3-9748a55f88e3" />

- "Check if pg_stat_statements is installed"

<img width="1163" height="313" alt="image" src="https://github.com/user-attachments/assets/c244183e-8a3f-4b6b-82e1-a59b1129a461" />

### **get_active_connections**

- "Show all active connections"

<img width="1156" height="542" alt="image" src="https://github.com/user-attachments/assets/10ce9c09-34d0-4b13-affd-2691bf282d02" />

- "List current sessions with database and user"

<img width="999" height="459" alt="image" src="https://github.com/user-attachments/assets/b1b6a1ab-6202-4bd2-b483-8be44ae4752e" />

### **get_postgresql_config**

- "Show all PostgreSQL configuration parameters"

<img width="1163" height="1031" alt="image" src="https://github.com/user-attachments/assets/ec6e7fb3-adcf-4c07-80e0-18415aa34cc1" />

- "Find all memory-related configuration settings"

<img width="1166" height="628" alt="image" src="https://github.com/user-attachments/assets/cf21d89c-31aa-42f7-bcc2-3bc20f2e09b8" />

### **get_database_list**

- "List all databases and their sizes"

<img width="1166" height="431" alt="image" src="https://github.com/user-attachments/assets/b9e19d81-dd41-436a-b171-e09a83cf4664" />

- "Show database list with owner information"

<img width="1166" height="493" alt="image" src="https://github.com/user-attachments/assets/127ecac1-44ab-40b7-b857-3621eb448283" />

### **get_table_list**

- "List all tables in the ecommerce database"

<img width="1166" height="506" alt="image" src="https://github.com/user-attachments/assets/a366d80b-3414-4316-9a26-caed13bffd70" />

- "Show table sizes in the public schema"

<img width="1166" height="403" alt="image" src="https://github.com/user-attachments/assets/6ed8d68a-55e0-4190-86e6-28f61fb38986" />

### **get_table_schema_info**

📋 **Features**: Column types, constraints, indexes, foreign keys, table metadata

⚠️ **Required**: `database_name` parameter must be specified

- "Show detailed schema information for the customers table in ecommerce database"
<img width="1237" height="1052" alt="image" src="https://github.com/user-attachments/assets/0ea0e65c-f213-4d5e-bc03-4194c75acfa0" />

- "Get column details and constraints for products table in ecommerce database"
<img width="1237" height="965" alt="image" src="https://github.com/user-attachments/assets/4560e222-505c-4f40-8cd4-82949055d174" />

- "Analyze table structure with indexes and foreign keys for orders table in sales schema of ecommerce database"
<img width="1237" height="1135" alt="image" src="https://github.com/user-attachments/assets/4b4689f1-bbf5-4509-860a-d86be5220f3d" />

- "Show schema overview for all tables in public schema of inventory database"
<img width="1237" height="569" alt="image" src="https://github.com/user-attachments/assets/16391a56-477d-4591-aaeb-7f48ba65b132" />

- "Get complete table structure including constraints and indexes for employees table in hr_system database"
<img width="1237" height="1129" alt="image" src="https://github.com/user-attachments/assets/19ff1135-c0a2-419d-aec5-f47dece5f523" />

- "Display column information with data types and constraints for inventory_items table in inventory database"
<img width="1237" height="958" alt="image" src="https://github.com/user-attachments/assets/474db771-6a86-4ff7-88c7-7c317b54f093" />

### **get_database_schema_info**

📋 **Features**: Schema owners, permissions, object counts, sizes, contents

⚠️ **Required**: `database_name` parameter must be specified

- "Show all schemas in ecommerce database with their contents"
<img width="1237" height="374" alt="image" src="https://github.com/user-attachments/assets/34704b3d-ccf5-41e7-8adf-88998ab4b3a6" />

- "Get detailed information about sales schema in ecommerce database"
<img width="1237" height="909" alt="image" src="https://github.com/user-attachments/assets/48e498e6-d69a-418a-8fff-4ad1c2195d18" />

- "Analyze schema structure and permissions for inventory database"
<img width="1237" height="993" alt="image" src="https://github.com/user-attachments/assets/4829e55a-3bc8-4bd7-a3af-b1c0f7ae22e6" />

- "Show schema overview with table counts and sizes for hr_system database"
<img width="1237" height="291" alt="image" src="https://github.com/user-attachments/assets/ffc9122c-1e84-4284-8584-4a9aeee259cd" />

### **get_table_relationships**

📋 **Features**: Foreign key relationships (inbound/outbound), cross-schema dependencies, constraint details

⚠️ **Required**: `database_name` parameter must be specified

💡 **Usage**: Leave `table_name` empty for database-wide relationship analysis

- "Show all relationships for customers table in ecommerce database"
<img width="1237" height="604" alt="image" src="https://github.com/user-attachments/assets/e0997e7c-2199-47dc-a207-65c91fbb4f78" />

- "Analyze foreign key relationships for orders table in sales schema of ecommerce database"
<img width="1237" height="746" alt="image" src="https://github.com/user-attachments/assets/354acaf1-c0af-486e-98c2-40dbd2818cb3" />

- "Get database-wide relationship overview for ecommerce database"
<img width="1237" height="1110" alt="image" src="https://github.com/user-attachments/assets/7785f065-7fbe-460f-b7bd-e6e027ab1dbc" />

- "Find all tables that reference products table in ecommerce database"
<img width="1237" height="397" alt="image" src="https://github.com/user-attachments/assets/c919ae0c-a407-44c6-a680-3b17c35059ba" />

- "Show cross-schema relationships in inventory database"
<img width="1237" height="634" alt="image" src="https://github.com/user-attachments/assets/0493fd84-e70e-4233-b2c8-1c1e514a4275" />

### **get_user_list**

- "List all database users and their roles"

<img width="1166" height="421" alt="image" src="https://github.com/user-attachments/assets/78f2a0b4-ce7e-450c-8db1-98d8c8d29fc8" />

- "Show user permissions for a specific database"

<img width="1166" height="541" alt="image" src="https://github.com/user-attachments/assets/f2fa279e-3697-48dd-9d39-8dca8cf02d51" />

### **get_index_usage_stats**

- "Analyze index usage efficiency"

<img width="1166" height="684" alt="image" src="https://github.com/user-attachments/assets/cea9cf4e-23ea-4315-8626-ac9019679752" />

- "Find unused indexes in the current database"

<img width="1166" height="762" alt="image" src="https://github.com/user-attachments/assets/04762aba-811e-4802-bd74-cd845f47052e" />

### **get_database_size_info**

- "Show database capacity analysis"

<img width="1166" height="571" alt="image" src="https://github.com/user-attachments/assets/3ee9f53d-7970-4eea-9f6e-ece6064cf530" />

### **get_table_size_info**

- "Show table and index size analysis"

<img width="1166" height="455" alt="image" src="https://github.com/user-attachments/assets/88bf914e-2623-456f-b0b3-39a616548338" />

### **get_vacuum_analyze_stats**

- "Show recent VACUUM and ANALYZE operations"

<img width="1166" height="590" alt="image" src="https://github.com/user-attachments/assets/6aa8044e-5bd7-472d-981c-7f4c25755af2" />

- "List tables needing VACUUM"

<img width="1166" height="438" alt="image" src="https://github.com/user-attachments/assets/7a1419ac-a569-4d1e-a48f-86c8310b94c0" />

### **get_lock_monitoring**

- "Show all current locks and blocked sessions"

<img width="1166" height="676" alt="image" src="https://github.com/user-attachments/assets/6346aa1c-da6a-49cf-ad2c-ae43a0a9f977" />

- "Show only blocked sessions with granted=false filter"

<img width="1166" height="271" alt="image" src="https://github.com/user-attachments/assets/0ff4c851-c9d2-49f9-b6d9-e315388fc9f8" />

- "Monitor locks by specific user with username filter"

<img width="1166" height="641" alt="image" src="https://github.com/user-attachments/assets/bd36b3cf-60cf-49ca-8746-71f8dd7b71d4" />

- "Check exclusive locks with mode filter"

<img width="1166" height="444" alt="image" src="https://github.com/user-attachments/assets/1efabdd1-c15c-496a-a09d-1239d09cca29" />

### **get_wal_status**

- "Show WAL status and archiving information"

<img width="1166" height="1068" alt="image" src="https://github.com/user-attachments/assets/c1f87d4a-a5be-4ca6-b2fe-dc6b20c3900c" />

- "Monitor WAL generation and current LSN position"

<img width="1166" height="766" alt="image" src="https://github.com/user-attachments/assets/72ae446f-9582-4a17-b6ff-50cb99552f97" />

### **get_replication_status**

- "Check replication connections and lag status"

<img width="1166" height="524" alt="image" src="https://github.com/user-attachments/assets/14c222ef-4ee2-40f7-be3d-a2f9a6f7b041" />

- "Monitor replication slots and WAL receiver status"

<img width="1166" height="502" alt="image" src="https://github.com/user-attachments/assets/829d5bba-b0ee-44da-8ad8-80c72ac166a5" />

### **get_database_stats**

- "Show comprehensive database performance metrics"

<img width="1864" height="1085" alt="image" src="https://github.com/user-attachments/assets/68995eb7-b378-47cf-b4e7-ea268149efdc" />

- "Analyze transaction commit ratios and I/O statistics"

<img width="1134" height="763" alt="image" src="https://github.com/user-attachments/assets/7e011c2a-db68-49ea-88db-9b645309bbd7" />

- "Monitor buffer cache hit ratios and temporary file usage"

<img width="1134" height="674" alt="image" src="https://github.com/user-attachments/assets/2480dbcb-a6f6-4adb-9798-9d6893a8e7f9" />

### **get_bgwriter_stats**

- "Analyze checkpoint performance and timing"

<img width="1134" height="1067" alt="image" src="https://github.com/user-attachments/assets/3110c69c-5666-4474-9b28-da0a062751c6" />

- "Show me checkpoint performance"

<img width="1134" height="966" alt="image" src="https://github.com/user-attachments/assets/69cb71d1-df89-4eb7-a246-6333b4f35818" />

- "Show background writer efficiency statistics"

<img width="1134" height="844" alt="image" src="https://github.com/user-attachments/assets/af0946d8-c266-4a00-9bb9-d7d24f7176c6" />

- "Monitor buffer allocation and fsync patterns"

<img width="1134" height="789" alt="image" src="https://github.com/user-attachments/assets/f9942623-14fb-4dea-88d6-84cd1a9b2a3f" />

### **get_all_tables_stats**

- "Show comprehensive statistics for all tables"

<img width="1134" height="736" alt="image" src="https://github.com/user-attachments/assets/d48493a1-4348-4a3f-8470-d00bafe89619" />

- "Include system tables with include_system=true parameter"

<img width="1595" height="1012" alt="image" src="https://github.com/user-attachments/assets/3547a519-a6b8-4862-8fae-73a3e39e010e" />

- "Analyze table access patterns and maintenance needs"

<img width="1158" height="589" alt="image" src="https://github.com/user-attachments/assets/5632cbee-f72f-403d-93be-6735f91fd3ce" />

### **get_user_functions_stats**

⚠️ **Requires**: `track_functions = pl` in postgresql.conf

- "Analyze user-defined function performance"

<img width="1158" height="462" alt="image" src="https://github.com/user-attachments/assets/d882fb01-3b1a-4a0a-9a5a-85e760e0ef30" />

- "Show function call counts and execution times"

<img width="1158" height="331" alt="image" src="https://github.com/user-attachments/assets/702cb693-e9e3-4c5f-a920-840d0211b20c" />

- "Identify performance bottlenecks in custom functions"

<img width="1158" height="558" alt="image" src="https://github.com/user-attachments/assets/5b60b081-0648-4ce6-aba0-41c4f4f4a7c3" />

### **get_table_io_stats**

💡 **Enhanced with**: `track_io_timing = on` for accurate timing

- "Analyze table I/O performance and buffer hit ratios"

<img width="1158" height="729" alt="image" src="https://github.com/user-attachments/assets/4b59222a-a153-4da7-a6bc-917f8d0fea9f" />

- "Identify tables with poor buffer cache performance"

<img width="1158" height="489" alt="image" src="https://github.com/user-attachments/assets/2866b032-f57d-4095-a521-d5228fd0f9c4" />

- "Monitor TOAST table I/O statistics"

<img width="1158" height="669" alt="image" src="https://github.com/user-attachments/assets/1423884a-82eb-4b3d-89ce-1e0fb7f61cae" />

### **get_index_io_stats**

💡 **Enhanced with**: `track_io_timing = on` for accurate timing

- "Show index I/O performance and buffer efficiency"

<img width="1158" height="595" alt="image" src="https://github.com/user-attachments/assets/74fb0fbe-e9c5-4f47-a583-96802fdbd850" />

- "Identify indexes causing excessive disk I/O"

<img width="1158" height="536" alt="image" src="https://github.com/user-attachments/assets/de3b82dc-79c9-47e9-a3dc-a0a5f9fbbf6e" />

- "Monitor index cache-friendliness patterns"

<img width="1158" height="608" alt="image" src="https://github.com/user-attachments/assets/8132fd5b-b857-42ae-ab9a-f24a86860de1" />


### **get_database_conflicts_stats**

- "Check replication conflicts on standby servers"

<img width="1158" height="576" alt="image" src="https://github.com/user-attachments/assets/a7197470-be69-4055-bfb0-09c012c14160" />

- "Analyze conflict types and resolution statistics"

<img width="1158" height="640" alt="image" src="https://github.com/user-attachments/assets/1ed64307-ef9f-4a34-97fd-60ebe9c0da91" />

- "Monitor standby server query cancellation patterns"

<img width="1158" height="653" alt="image" src="https://github.com/user-attachments/assets/db68bc61-0f08-4289-bd53-743edee21775" />

- "Monitor WAL generation and current LSN position"

<img width="1158" height="868" alt="image" src="https://github.com/user-attachments/assets/82f9de4e-1105-4d14-84f1-8d82031518ce" />

### **get_replication_status**

- "Check replication connections and lag status"

<img width="1158" height="766" alt="image" src="https://github.com/user-attachments/assets/1c213239-ccd2-4fa6-ae75-19b58a751f0e" />

- "Monitor replication slots and WAL receiver status"

<img width="1158" height="514" alt="image" src="https://github.com/user-attachments/assets/3ca085ab-689a-41f1-ad60-ce7254a223d8" />

## 🚀 Version-Aware Tools (Auto-Adapting)

### **get_io_stats** (New!)

📈 **PG16+**: Full pg_stat_io with timing, backend types, and contexts

📊 **PG12-15**: Basic pg_statio_* fallback with buffer hit ratios

- "Show comprehensive I/O statistics" (PostgreSQL 16+ provides detailed breakdown)

<img width="1402" height="939" alt="image" src="https://github.com/user-attachments/assets/4043f5c6-cfc3-44c2-973c-ad61319d2f00" />

- "Analyze I/O statistics"

<img width="1551" height="875" alt="image" src="https://github.com/user-attachments/assets/fa7b455c-3e17-4f97-bea4-b9c4bb943358" />

- "Analyze buffer cache efficiency and I/O timing"

<img width="1172" height="976" alt="image" src="https://github.com/user-attachments/assets/818d35dc-8d85-48ad-be27-b3015c11ceaf" />

- "Monitor I/O patterns by backend type and context"

<img width="1440" height="1043" alt="image" src="https://github.com/user-attachments/assets/70625903-02e5-41f7-ab83-3eda1a175062" />

### **get_bgwriter_stats** (Enhanced!)

📈 **PG15**: Separate checkpointer and bgwriter statistics (unique feature)

📊 **PG12-14, 16+**: Combined bgwriter stats (includes checkpointer data)

- "Show background writer and checkpoint performance"

<img width="1198" height="895" alt="image" src="https://github.com/user-attachments/assets/035568a0-bb6d-4170-8719-95ebdb484c42" />

### **get_server_info** (Enhanced!)

- "Show server version and compatibility features"

<img width="1198" height="843" alt="image" src="https://github.com/user-attachments/assets/ed96828f-da7b-4e9d-8dc0-9962de8f3956" />

- "Check server compatibility"

<img width="1198" height="609" alt="image" src="https://github.com/user-attachments/assets/e0b7bb66-1be1-4c6b-883b-f54f5ed3f4bc" />

- "Check what MCP tools are available on this PostgreSQL version"

<img width="1198" height="582" alt="image" src="https://github.com/user-attachments/assets/3f09c06f-b181-49b2-b79e-9329ae7ca105" />

- "Displays feature availability matrix and upgrade recommendations"

<img width="1198" height="787" alt="image" src="https://github.com/user-attachments/assets/62c7aa8f-cfbf-4046-a8cd-d0b6fb484078" />

## 🟡 Extension-Dependent Tools

### **get_pg_stat_statements_top_queries** (Requires `pg_stat_statements`)

- "Show top 10 slowest queries"

<img width="1198" height="804" alt="image" src="https://github.com/user-attachments/assets/bbd33452-5e04-4290-af22-ea30af8177bd" />

- "Analyze slow queries in the inventory database"

<img width="1198" height="1066" alt="image" src="https://github.com/user-attachments/assets/37f6ffa4-16c1-4786-b0cb-b7f1e543cdb5" />

### **get_pg_stat_monitor_recent_queries** (Optional, uses `pg_stat_monitor`)

- "Show recent queries in real time"

<img width="1547" height="821" alt="image" src="https://github.com/user-attachments/assets/6d0e2a34-690f-4f47-b6fe-e930d23264b7" />

- "Monitor query activity for the last 5 minutes"

<img width="1547" height="1094" alt="image" src="https://github.com/user-attachments/assets/f0be3f36-ccea-4a8c-aa8b-0bb15b8e0e07" />

