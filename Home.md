Welcome to the win7 wiki!
<?php
if($argc != 3 ){
        die("Usage: mpi.php <ipaddress> <community>\n");
}
array_shift($argv);
$ipaddress = $argv[0];
$community = $argv[1];

$mib174311_cmd = "/usr/bin/snmpwalk -v2c -c $community $ipaddress 1.3.6.1.2.1.17.4.3.1.1";
$mib174312_cmd = "/usr/bin/snmpwalk -v2c -c $community $ipaddress 1.3.6.1.2.1.17.4.3.1.2";
$ifIndex_cmd ="/usr/bin/snmpwalk -v2c -c $community $ipaddress 1.3.6.1.2.1.17.1.4.1.2"; 
$ifName_cmd="/usr/bin/snmpwalk  -v2c -c $community $ipaddress ifMIB.ifMIBObjects.ifXTable.ifXEntry.ifName";

$m1 = array();$m2 = array();$m3 = array();$m4 = array();

@exec($mib174311_cmd,&$output0,&$return);
if ($return == '0'){
        //print_r($output);
        foreach ($output0 as $item0){
                $i0 = split('[:.=\ ]',$item0);
                array_push($m1,$i0);
        }
} else {
        print "Error!! mib 17.4.3.1.1 Got a error \n";
}

@exec($mib174312_cmd,&$output1,&$return);
if ($return == '0'){
        //print_r($output);
        foreach ($output1 as $item1){
                $i1 = split('[:.=\ ]',$item1);
                array_push($m2,$i1);
        }
} else {
     print "Error!! mib 17.4.3.1.2 Got a error \n";
}

@exec($ifIndex_cmd,&$output2,&$return);
if($return == '0'){
//      print_r($output2);
        foreach ($output2 as $item2){
        $i2 = split('[:.=\ ]',$item2);
         array_push($m3,$i2);
        }
//      print_r($m3);
} else {
        print "Error!! Can not Get ifIndex\n";
}

@exec($ifName_cmd,&$output3,&$return);
if($return == '0'){
//      print_r($output3);
        foreach ($output3 as $item3){
        $i3 = split('[:.=\ ]',$item3);
         array_push($m4,$i3);
        }
//      print_r($m4);
} else {
        print "Error!! Can not Get ifName\n";
}

if(file_exists("/root/ip-mac.txt")){
        $ipmac = file("/root/ip-mac.txt");
}else{
        $ipmac=array();
}

$t= array();
foreach ($ipmac as $item){
        $pieces = explode(" ",$item);
        $t[strtoupper($pieces[2])] = $pieces[0];
}
//print_r($t);

foreach($m1 as $itemx){
    $oct_mac = $itemx[8].$itemx[9].$itemx[10].$itemx[11].$itemx[12].$itemx[13];
    $hex_mac = $itemx[18].':'.$itemx[19].':'.$itemx[20].':'.$itemx[21].':'.$itemx[22].':'.$itemx[23];
    foreach ($m2 as $itemy){
        $oct_mac2 = $itemy[8].$itemy[9].$itemy[10].$itemy[11].$itemy[12].$itemy[13];
        if ($oct_mac2 == $oct_mac){
            $port_int = $itemy[18];
                        foreach( $m3 as $itemz){
                                if($itemz[8] == $port_int){
                                        $port_idx = $itemz[13];
                                        foreach ( $m4 as $itema){
                                                if ( $itema[3] == $port_idx){
                                                        if($ipaddress == '121.9.227.100'){$port_name = $itema[9];}
                                                        else {$port_name = $itema[8];}
                                                        //      $port_name = $itema[8];
                                                                //print "$hex_mac $port_name\n";
                                                                foreach ($t as $k => $v){
                                                                if( $k == $hex_mac){
                                                                print  $hex_mac." -- ".$v." -- ".$port_name."\n";
                                                                }
                                                        }
                                                }
                                        }
                                }
                        }
        }
    }
}