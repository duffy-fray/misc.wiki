```shell
#  Function to format and build go app.
fb() {
	echo "Formatting..."
	go fmt &&

	echo "Building..."
	go build
}

gorun(){
	
	env=$1
	folderName=${PWD##*/}
	appName=$folderName

	./$appName --env=$env
}


# Function to format, build, and run go application.
fbr() {
	
	env=$1	
	folderName=${PWD##*/}
	appName=$folderName
	
	echo "Formatting..."
	go fmt &&

	echo "Building..."
	go build

	./$appName --env=$env

}


# Function to format, build, and run go application then clear the buffer after 2 seconds.
fbrc() {
	
	env=$1	
	folderName=${PWD##*/}
	appName=$folderName
	
	echo "Formatting..."
	go fmt &&

	echo "Building..."
      	go build 

	./$appName --env=$env & sleep 1 &&

	# Clears buffer for iTerm
	printf '\e]50;ClearScrollback\a'  && 

	# Simualtes cmd+k to clear buffer in application
	osascript -e 'tell application "System Events" to keystroke "k" using command down' 
	
	fg %+

}

# generates apidocs with correct flags - properly sets node version if incorrect
genapidocs(){
	currentNode=$(nvm current)
	currentNodeMajor=${currentNode:1:1}
	
	if [ $currentNodeMajor == 0 ]
       	then
		nvm use 7.4
	fi

	apidoc -i ./ -o ./docs

}

# runs govendor update github.com/Snap-AV/pkg-go-<WHATEVER> (i.e. logging, resource-manager)
ovu(){
	govendor update github.com/Snap-AV/pkg-go-$1
}



