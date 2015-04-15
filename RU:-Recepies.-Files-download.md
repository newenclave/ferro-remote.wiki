Тут 2 способа слить файл с устройства.

###Способ 1 

```lua

function main( argv )
	
    local path = argv[1]
    local out  = argv[2]
    if not path then return end
    if not out then
        out = "pulled.file"
    end	

    local fs   = fr.client.fs
    local file = fs.file
    local f, e = file.open( path, "rb" )
    local out, eout = io.open( out, "wb" )
    if f and out then
        f:seek( 0, "end" )   
        print( "file size:", f:tell( ) )
        f:seek( 0 )
        local d = f:read( )
        while d do 
            out:write( d )
            d = f:read( ) 
        end
        f:close( ) 
    else
        print( "remote error:", e, "local error:", eout )
	end
end

```

###Споcоб 2:

```lua
file = fr.client.fs.file

function file_get( from, to, maximum_block )

	local eq = fr.client.event_queue	

	local function impl( input, output )
		local d = input:read( maximum_block )	
		if d then 
			print( "got", string.len(d), "bytes" )
			output:write( d )
			eq.post( impl, input, output )
		else
			input:close( )
			output:close( ) 
			fr.exit( )
		end
	end	

    local f, e = file.open( from, "rb" )
    local out, eout = io.open( to, "wb" )
	
    if f and out then 
        impl( f, out )
    else 
        print( "remote error:", e, "local error:", eout )
    end
	
end

function main( argv )
    fr.run( )	
    local path = argv[1]
    local out  = argv[2]
    if not path then return end
    if not out then
        out = "pulled.file"
    end	
	
    file_get( path, out )
end
```