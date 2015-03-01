Welcome to the Serveur wiki!


# Curl command

Every curl command we can use to retrieve informations from the database

##			/USER

curl -X POST -d "email=durandPD&login=duranddebile&passwordhashed=pd" localhost:3000/user


curl -X PUT -d "id=45&email=test@test&login=bozotet&passwordhashed=guizmtesto" localhost:3000/user

curl -X GET -d "id=45" localhost:3000/user

curl -X DELETE -d "token=2345" localhost:3000/user

##			/USER/ACTION

curl -X POST -d "email=salut&login=bozo&hashed=guizmo" localhost:3000/user/action

curl -d "token=2345" localhost:3000/user/action

curl -X DELETE -d "token=2345" localhost:3000/user/action

##			/APPLET

curl -X POST -d "token=0897&name=oklm&duration=HH:MM" localhost:3000/applet


curl -X PUT -d "token=0897&name=oklm&id=89&duration=HH:MM" localhost:3000/applet

curl -d "token=2345&all=true" localhost:3000/applet

curl -X DELETE -d "token=2345&id=int" localhost:3000/applet


##			/APPLET/DONE

curl -d "token=2345&all=false" localhost:3000/applet/done



##			/DOMAIN

curl -X POST -d "token=0897&name=reseau&description=troplong" localhost:3000/domain


curl -X PUT -d "token=0897&name=pasbeau&id=89&description=penible" localhost:3000/domain

curl -d "token=234" localhost:3000/domain

curl -X DELETE -d "token=2345&id=int" localhost:3000/domain


