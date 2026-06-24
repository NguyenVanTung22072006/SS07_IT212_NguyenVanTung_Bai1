Prompt B tối ưu nhất vì có đủ 4 cấu phần kỹ thuật:

* Input: Chuỗi XML gồm id, amount, status.  
* Processing: Parse XML bằng DOM/SAX, kiểm tra amount \> 0, id không rỗng, xử lý lỗi XML.  
* Output: Trả về List\<TransactionDTO\>.  
* Language: Java 17\.

Ngoài ra còn áp dụng Dry-run CoT: mô tả thuật toán → chạy thử với XML lỗi → sinh code nên giảm nguy cơ lỗi logic.

## Loại phương án khác

* A: Quá chung chung, AI dễ bỏ sót kiểm tra dữ liệu biên và lỗi parse XML.  
* C: Chọn công nghệ không phù hợp (Stream song song, lưu DB trực tiếp), bỏ qua kiểm định dữ liệu.

## Mã nguồn Java

import java.io.StringReader;  
import java.util.ArrayList;  
import java.util.List;

import javax.xml.parsers.DocumentBuilder;  
import javax.xml.parsers.DocumentBuilderFactory;

import org.w3c.dom.\*;  
import org.xml.sax.InputSource;

record TransactionDTO(String id, double amount, String status) {}

class InvalidTransactionException extends RuntimeException {  
    public InvalidTransactionException(String message) {  
        super(message);  
    }  
}

public class TransactionParser {

    public static List\<TransactionDTO\> parse(String xml) {  
        try {  
            List\<TransactionDTO\> result \= new ArrayList\<\>();

            DocumentBuilder builder \=  
                DocumentBuilderFactory.newInstance()  
                    .newDocumentBuilder();

            Document doc \=  
                builder.parse(new InputSource(  
                    new StringReader(xml)));

            NodeList nodes \=  
                doc.getElementsByTagName("transaction");

            for (int i \= 0; i \< nodes.getLength(); i++) {  
                Element e \= (Element) nodes.item(i);

                String id \=  
                    e.getElementsByTagName("id")  
                     .item(0).getTextContent();

                double amount \=  
                    Double.parseDouble(  
                        e.getElementsByTagName("amount")  
                         .item(0).getTextContent());

                String status \=  
                    e.getElementsByTagName("status")  
                     .item(0).getTextContent();

                if (id \== null || id.isBlank())  
                    throw new InvalidTransactionException("Invalid id");

                if (amount \<= 0\)  
                    throw new InvalidTransactionException("Invalid amount");

                result.add(  
                    new TransactionDTO(id, amount, status)  
                );  
            }

            return result;

        } catch (Exception ex) {  
            throw new InvalidTransactionException(  
                "XML parsing failed: " \+ ex.getMessage()  
            );  
        }  
    }  
}

