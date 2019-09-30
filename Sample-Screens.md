
#### [Linked ComboBox](http://gwt-ext.com/demo/#linkedComboBox)
```java
import java.io.Serializable;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.Iterator;
import java.util.List;
import java.util.Map;
import java.util.Set;

import com.gwtext.client.core.EventObject;
import com.gwtext.client.data.FieldDef;
import com.gwtext.client.data.ObjectFieldDef;
import com.gwtext.client.data.Record;
import com.gwtext.client.data.RecordDef;
import com.gwtext.client.data.SimpleStore;
import com.gwtext.client.data.Store;
import com.gwtext.client.data.StringFieldDef;
import com.gwtext.client.widgets.Button;
import com.gwtext.client.widgets.Panel;
import com.gwtext.client.widgets.event.ButtonListenerAdapter;
import com.gwtext.client.widgets.form.ComboBox;
import com.gwtext.client.widgets.form.Field;
import com.gwtext.client.widgets.form.FieldSet;
import com.gwtext.client.widgets.form.TextField;
import com.gwtext.client.widgets.form.event.ComboBoxListenerAdapter;

public class DependentComboBox {
    
    Panel contentPane = new Panel();
    public void createView() {
        contentPane.setTitle("Referenced ComboBox example view");
        contentPane.setButtonAlign(com.gwtext.client.core.Position.CENTER);
        contentPane.setFrame(true);
        contentPane.setBorder(true);
        contentPane.setSize(378, 247);
        
        final ReferencedComboBox nominationFrom = new ReferencedComboBox();
        nominationFrom.setWidth(150);
        nominationFrom.setFieldLabel("From :");
        nominationFrom.setForceSelection(true);
        nominationFrom.setReadOnly(true);
        
        final ReferencedComboBox nominationTo = new ReferencedComboBox();
        nominationTo.setWidth(150);
        nominationTo.setFieldLabel("To :");
        nominationTo.setForceSelection(true);
        nominationTo.setReadOnly(true);
        
        final TextField gateTime = new TextField("Time :", "time", 150);
        gateTime.setAllowBlank(false);
        
        FieldSet loginDataSet = new FieldSet();
        loginDataSet.add(nominationFrom);
        loginDataSet.add(nominationTo);
        loginDataSet.add(gateTime);
        contentPane.add(loginDataSet);
        
        { // On server call get the data and execute the following
            String excelSheet = "1,A,A1~1,B,B1~1,C,C1~~2,A,A2~2,B,B2~~3,A,A3~3,B,B3";
            sheet = getExcelData(excelSheet, "~~", "~", ",");
            
            nominationFrom.addRecordsFromList( getAllNominationGridDetails_XAXIS() );
            nominationFrom.setPreselectValueAt(0);
            
            nominationFrom.addListener(new ComboBoxListenerAdapter() {
                @Override
                public void onFocus(Field field) { }
                @Override
                public void onSelect(ComboBox comboBox, Record record, int index) {
                    String selectedValue = record.getAsString("name");
                    comboBox.setValue(selectedValue);
                    
                    gateTime.setValue("");
                    
                    nominationTo.emptyStore();
                    nominationTo.addRecordsFromList( getAllNominationGridDetails_YAXIS(selectedValue) );
                    nominationTo.setPreselectValueAt(0);
                }
            });
            nominationTo.addListener(new ComboBoxListenerAdapter() {
                @Override
                public void onSelect(ComboBox comboBox, Record record, int index) {
                    String selectedValue = record.getAsString("name");
                    comboBox.setValue(selectedValue);
                    
                    gateTime.setValue( matrix.get(selectedValue) );
                }
            });
        }
        
        Button buttonCancel = new Button("Cancel");
        buttonCancel.addListener(new ButtonListenerAdapter() {
            public void onClick(Button button, EventObject e) {
                dispose();
            }
        });
        contentPane.addButton(buttonCancel);
    }
    Map<String, Object> sheet = new HashMap<String, Object>();
    Map<String, String> matrix = new HashMap<String, String>();
    public List<KeyValueStore> getAllNominationGridDetails_XAXIS() {
        List<KeyValueStore> store = new ArrayList<KeyValueStore>();
        
        Set<String> keySet = sheet.keySet();
        int i = 1;
        for (Iterator<String> iterator = keySet.iterator(); iterator.hasNext();) {
            String string = (String) iterator.next();
            store.add( new KeyValueStore(""+i, string) );
            i++;
        }
        return store;
    }
    public List<KeyValueStore> getAllNominationGridDetails_YAXIS(String keyName) {
        List<KeyValueStore> store = new ArrayList<KeyValueStore>();
        matrix = (Map<String, String>) sheet.get(keyName);
        Set<String> keySet = matrix.keySet();
        int i = 1;
        for (Iterator<String> iterator = keySet.iterator(); iterator.hasNext();) {
            String string = (String) iterator.next();
            store.add( new KeyValueStore(""+i, string) );
            i++;
        }
        return store;
    }
    
    private static Map<String, Object> getExcelData(String excelSheet, String recordSaperator, String rowSplit, String columnSplit) {
        Map<String, Object> sheet = new HashMap<String, Object>();
        
        String[] records = excelSheet.split(recordSaperator);
        for (int i = 0; i < records.length; i++) {
            Map<String, String> matrix = new HashMap<String, String>();
            String[] rows = records[i].split(rowSplit);
            String key = null;
            for (int j = 0; j < rows.length; j++) {
                String[] cloumns = rows[j].split(columnSplit);
                String XAxis = cloumns[0];
                String YAxis = cloumns[1];
                String value = cloumns[2];
                if (j == 0) {
                    key = XAxis;
                }
                matrix.put(YAxis, value);
            }
            
            if (key != null) {
                System.out.println("Matrix: "+matrix);
                sheet.put(key, matrix);
            }
        }
        return sheet;
    }
    private void dispose() {
        // Enable Called Button.
        contentPane = null;
    }
}
class ReferencedComboBox extends ComboBox {
    protected Store store;
    protected RecordDef recordDef;
    public ReferencedComboBox() {
        emptyStore();
    }
    public void emptyStore() {
        FieldDef[] fieldDefs = new FieldDef[] { new ObjectFieldDef("id"), new StringFieldDef("name") };
        recordDef = new RecordDef(fieldDefs);
        store = new SimpleStore(0, fieldDefs, new Object[][] {});
        setStore(store);
        
        setValueField("id");
        setDisplayField("name");
    }
    public void addRecordsFromList(List<KeyValueStore> elements) {
        Record[] records = new Record[elements.size()];
        int i = 0;
        for (KeyValueStore element : elements) {
            records[i++] = recordDef.createRecord(new Object[] { element.getId(), element.getName() });
        }
        store.add(records);
    }
    public void setPreselectValueAt(int index) {
        setValue(store.getRecordAt(index).getAsString("id"));
    }
}
class KeyValueStore implements Serializable {
    private static final long serialVersionUID = 1L;
    private String id;
    private String name;
    
    // For Serialization process default constructor is mandetory.
    public KeyValueStore() { }
    public KeyValueStore(String id, String name) {
        this.id = id;
        this.name = name;
    }
    
    public String getId() {
        return id;
    }
    public String getName() {
        return name;
    }
}
```