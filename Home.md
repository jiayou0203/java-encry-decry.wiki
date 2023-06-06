Welcome to the java-encry-decry wiki!


import java.net.URLEncoder;
import java.nio.charset.Charset;
import java.security.*;
import java.security.spec.InvalidKeySpecException;
import java.security.spec.PKCS8EncodedKeySpec;
import java.security.spec.X509EncodedKeySpec;
import java.util.Base64;

public class PPUtils {

    private static final String PP_DEVICE_TYPE = "";

    private static final String PP_CLIENT_CODE = "";

    private static final String DEVICEVERSION = "";

    private static final String PP_CLIENT_VER = PP_CLIENT_CODE + "";
    private static final String BASE64PRIVATEKEY = "私钥补充在这里";
    private static char[] a = "".toCharArray();

    public static void main(String[] args) throws Exception {
        String deviceInfo = "";  // android id
    //    deviceInfo = "";  // android id
        deviceInfo="";
        String ppDeviceId = deviceInfo + "";
        System.out.println(ppDeviceId);
        String ppTimestamp = System.currentTimeMillis() + "";
        System.out.println(ppTimestamp);
        String sign1 = PPUtils.makeSign(ppDeviceId + PP_DEVICE_TYPE + PP_CLIENT_VER + ppTimestamp + "");  
        System.out.println(sign1);
    //    String body = "";
    //1    String body="";
        String body="";
        System.out.println(body);
        String signedData = makeSign(body);
        System.out.println(signedData);

//        System.out.println(getMD5("" + ""));


    }

//rsa MD5withRSA  实现
    public static String makeSign(String body) throws NoSuchAlgorithmException, InvalidKeySpecException, InvalidKeyException, SignatureException {
        byte[] privateKeyBytes = Base64.getDecoder().decode(BASE64PRIVATEKEY);
        PKCS8EncodedKeySpec keySpec = new PKCS8EncodedKeySpec(privateKeyBytes);
        KeyFactory keyFactory = KeyFactory.getInstance("RSA");
        PrivateKey privateKey = keyFactory.generatePrivate(keySpec);
        Signature signature = Signature.getInstance("MD5withRSA");
        signature.initSign(privateKey);
        signature.update(body.getBytes());
        byte[] signedData = signature.sign();
        String re = Base64.getEncoder().encodeToString(signedData);
        return URLEncoder.encode(re);
    }

    public static String getMD5(String sb6) throws NoSuchAlgorithmException {
        MessageDigest messageDigest = MessageDigest.getInstance("MD5");
        byte[] bytes = sb6.getBytes(Charset.forName("utf-8"));
        byte[] digest = messageDigest.digest(bytes);
        StringBuilder sb7 = new StringBuilder(digest.length * 2);

        for (byte b2 : digest) {
            sb7.append(a[(b2 >> 4) & 15]);
            sb7.append(a[b2 & 15]);
        }
        String sb8 = sb7.toString();
        return sb8;
    }
}
