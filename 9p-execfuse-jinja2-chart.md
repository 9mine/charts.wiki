# 9p-execfuse-jinja2 chart
Compiles provided values to syntetic filesystem which is registered in grid as a service when deployed.

Main keys is values:

`fs` - filesystem described in raw yml format. Compiles with [execfuse-jinja2](https://github.com/9mine/execfuse-jinja2) and mounts with [execfuse](https://github.com/metacoma/execfuse/tree/wrapper)

Example usage: 

    fs: |
        {% include './common.j2' %}
        fs:
            # /
            "/":   
                getattr: 
                    sh: *dir                                                 
                readdir: 
                    list: 
                        - first_directory
                        - second_directory
                        - tempfile
                # /first_directory
                "/first_directory":                               
                    name: self_reference_var
                    getattr: 
                        sh: *dir
                    readdir: 
                        sh: |
                        echo last
                    # /first_directory/last
                    "/last":
                        getattr:
                            sh: *file
                        read_file:
                            sh: |
                                echo hello
                # /second_directory
                "/second_directory":
                    getattr: 
                        sh: *dir
                    readdir:
                        sh:
                # /[a-z]+
                "/[a-z]+":
                    getattr:
                        sh: *file
                    read_file:
                        echo parent directory is ${self_reference_var}
                    write_file:
                        touch ~/newfile

`profile` - file, which is executed by [inferno sh](http://man.cat-v.org/inferno/1/sh) on startup. May contain following lines 

> load std

Will load [std](http://man.cat-v.org/inferno/1/sh-std)

> ndb/dns  
> ndb/cs

For DNS names resolving


> for host_var in `{ os env } { '{'$host_var'}' }

Will made all envionmental variables passed to host machine (container) available in shell

> mount -A tcp!registry!registry /mnt/registry

If host `registry` exists, will mount it as a service registry


> grid/reglisten -A -r description ${quote $NINEP_DESCRIPTION} 'tcp!*!'^$port { export $dir &} 

Register filesystem in grid as a service with specified description, export and listen for incoming requests on port specified

> test -n $status && os pkill -9 emu-g

This command will kill container if previous command is failed (i.e. registering in grid failed due to names duplication)

Example usage: 

    profile: |  
        load file2chan
        load std
        ndb/cs
        for host_var in `{ os env } { '{'$host_var'}' }
        
        dir = $EXPORT_PATH
        port = $NINEP_PUBLIC_PORT
        
        test -d /tmp || mkdir /tmp
        test -d /mnt/registry || mkdir -p /mnt/registry
        mount -A tcp!registry!registry /mnt/registry
        
        echo $NINEP_PUBLIC_HOST > /dev/sysname 
        grid/reglisten -A -r description ${quote $NINEP_DESCRIPTION} 'tcp!*!'^$port { export $dir &} 
        test -n $status && os pkill -9 emu-g

