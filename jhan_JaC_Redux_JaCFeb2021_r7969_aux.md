This is the dir structure of JULES:
===================================
 control/
 initialisation/
 io/
 params/
 science/
 util/

This is the intended dir structure of JULES+CABLE:
===================================
 control/cable/
 initialisation/cable/
 io/cable/
 params/cable/
 science/
 science_cable/
 util/cable/
===================================

This is the dir structure of CABLE-3.0:
===================================
 science/
 params/
 util/
 coupled/
 offline/

CABLE-3.0 mapped onto JULES+CABLE
==================================#  coupled/        >  control/cable/
 science/         =>  science_cable/
 params/          =>  params/cable/
 util/            =>  util/cable/

CABLE-3.0: coupled/ => JULES:
==================================#  coupled/initialisation/  > initialisation/cable/
 coupled/io/               => io/cable/
 coupled/util/             => util/cable/
 coupled/control/          => control/cable/control/
 coupled/science_jls/      => control/cable/science_jls/
