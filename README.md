
import javafx.application.Application;
import javafx.collections.FXCollections;
import javafx.collections.ObservableList;
import javafx.geometry.Insets;
import javafx.scene.Scene;
import javafx.scene.control.*;
import javafx.scene.layout.*;
import javafx.stage.Stage;
import javafx.beans.property.SimpleStringProperty;
import javafx.beans.property.StringProperty;

public class VehicleInsuranceApp extends Application {

    private TableView<InsuranceRecord> table;
    private ObservableList<InsuranceRecord> data;

    @Override
    public void start(Stage primaryStage) {
        primaryStage.setTitle("Vehicle Insurance Management System");

        Label ownerLabel = new Label("Owner Name:");
        TextField ownerField = new TextField();

        Label vehicleLabel = new Label("Vehicle Number:");
        TextField vehicleField = new TextField();

        Label typeLabel = new Label("Insurance Type:");
        ComboBox<String> typeBox = new ComboBox<>();
        typeBox.getItems().addAll("Comprehensive", "Third Party", "Own Damage");

        Label dateLabel = new Label("Expiry Date:");
        DatePicker datePicker = new DatePicker();

        Button addButton = new Button("Add");
        Button deleteButton = new Button("Delete");
        Button clearButton = new Button("Clear");

        data = FXCollections.observableArrayList();
        table = new TableView<>(data);

        TableColumn<InsuranceRecord, String> colOwner = new TableColumn<>("Owner");
        colOwner.setCellValueFactory(e -> e.getValue().ownerProperty());

        TableColumn<InsuranceRecord, String> colVehicle = new TableColumn<>("Vehicle No");
        colVehicle.setCellValueFactory(e -> e.getValue().vehicleProperty());

        TableColumn<InsuranceRecord, String> colType = new TableColumn<>("Insurance Type");
        colType.setCellValueFactory(e -> e.getValue().typeProperty());

        TableColumn<InsuranceRecord, String> colDate = new TableColumn<>("Expiry Date");
        colDate.setCellValueFactory(e -> e.getValue().dateProperty());

        table.getColumns().addAll(colOwner, colVehicle, colType, colDate);

        addButton.setOnAction(e -> {
            if (!ownerField.getText().isEmpty() && !vehicleField.getText().isEmpty() &&
                typeBox.getValue() != null && datePicker.getValue() != null) {
                data.add(new InsuranceRecord(ownerField.getText(), vehicleField.getText(),
                        typeBox.getValue(), datePicker.getValue().toString()));
                ownerField.clear();
                vehicleField.clear();
                typeBox.setValue(null);
                datePicker.setValue(null);
            } else {
                showAlert("Please fill all fields before adding!");
            }
        });

        deleteButton.setOnAction(e -> {
            InsuranceRecord selected = table.getSelectionModel().getSelectedItem();
            if (selected != null) data.remove(selected);
            else showAlert("Select a record to delete.");
        });

        clearButton.setOnAction(e -> {
            data.clear();
            showAlert("All records cleared!");
        });

        GridPane form = new GridPane();
        form.setVgap(10);
        form.setHgap(10);
        form.setPadding(new Insets(10));
        form.add(ownerLabel, 0, 0);
        form.add(ownerField, 1, 0);
        form.add(vehicleLabel, 0, 1);
        form.add(vehicleField, 1, 1);
        form.add(typeLabel, 0, 2);
        form.add(typeBox, 1, 2);
        form.add(dateLabel, 0, 3);
        form.add(datePicker, 1, 3);
        form.add(addButton, 0, 4);
        form.add(deleteButton, 1, 4);
        form.add(clearButton, 1, 5);

        VBox root = new VBox(10, form, table);
        root.setPadding(new Insets(15));

        Scene scene = new Scene(root, 700, 500);
        primaryStage.setScene(scene);
        primaryStage.show();
    }

    private void showAlert(String message) {
        Alert alert = new Alert(Alert.AlertType.INFORMATION, message, ButtonType.OK);
        alert.showAndWait();
    }

    public static void main(String[] args) {
        launch(args);
    }
}

class InsuranceRecord {
    private final StringProperty owner;
    private final StringProperty vehicle;
    private final StringProperty type;
    private final StringProperty date;

    InsuranceRecord(String owner, String vehicle, String type, String date) {
        this.owner = new SimpleStringProperty(owner);
        this.vehicle = new SimpleStringProperty(vehicle);
        this.type = new SimpleStringProperty(type);
        this.date = new SimpleStringProperty(date);
    }

    public StringProperty ownerProperty() { return owner; }
    public StringProperty vehicleProperty() { return vehicle; }
    public StringProperty typeProperty() { return type; }
    public StringProperty dateProperty() { return date; }
}
