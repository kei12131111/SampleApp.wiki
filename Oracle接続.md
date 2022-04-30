
```
public class DBManager {
	/* ドライバクラス名 /
	private static final String DRIVER = "oracle.jdbc.driver.OracleDriver";

	/* 接続するDBURL /
	private static final String URL = " jdbc:oracle:thin:@//xxx:1521:orcl";
	
   /* DB 接続するためのユーザ名 /
	private static final String USER_NAME = "hr";

	/* DB接続するためのパスワード /
	private static final String PASSWORD = "oracle";

	/*
	 * DBと接続する
	 * 
	 * @return DBコネクション
	 * 
	 * @throws ClassNotFoundException ドライバクラスが見つからなかった場合
	 * 
	 * @throws SQLException DB接続に失敗した場合
	 */

	public static Connection getConnection() throws ClassNotFoundException, SQLException {
		// JDBCドライバクラスをJMに登録
		Class.forName(DRIVER);

		// DBに接続
		Connection conn = DriverManager.getConnection(URL, USER_NAME, PASSWORD);
		System.out.println("DBに接続しました");

		return conn;

	}

	/**
	 * DBとの接続を切断する
	 * 
	 * @param connection DBとの接続情報
	 */

	public static void close(Connection connection) {
		if (connection != null) {
			try {
				connection.close();
				System.out.println("DBと切断しました");

			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
	}

	/**
	  PreparedStatement をクローズする
	 * 
	 * @param preparedStatement ステートメント情報
	 */
	public static void close(PreparedStatement preparedStatement) {
		if (preparedStatement != null) {
			try {
				preparedStatement.close();
			} catch (SQLException e) {
				e.printStackTrace();

			}
		}
	}

	/*
	 * ResultSet をクローズする
	 * 
	 * @param resultSet SQL検索結果
	 */
	public static void close(ResultSet resultSet) {
		if (resultSet != null) {
			try {
				resultSet.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
	}
}

//package jdbc_sample_1;
//
//import java.sql.Connection;
//import java.sql.DriverManager;
//import java.sql.PreparedStatement;
//import java.sql.ResultSet;
//import java.sql.SQLException;
//
///**
// * @author matuk
// *
// */
//public class DBManager {
//
//	/**
//	 * @param args
//	 */
//	public static void main(String[] args) {
//		// TODO 自動生成されたメソッド・スタブ
//		Connection conn = null;
//		try {
//			// JDBCドライバー読み込み
//			Class.forName("oracle.jdbc.driver.OracleDriver");
//
//			// 下記の何れかでデータベース接続（ユーザー名：DBUSER パスワード：0000 ネットサービス名：orclpdb プラガブルDB名：orclpdbの場合）
//			// OCI接続の場合
//			conn = DriverManager.getConnection("jdbc:oracle:thin:@//xxx:1521:orcl");
//
//			// 事前にデータベースに作成したTESTテーブルに対してSELECT文を準備
//			String sql = "SELECT ID, NAME FROM TEST";
//
//			// DBにSELECT文を送信する為にPreparedStatementインスタンスに格納
//			PreparedStatement ps = conn.prepareStatement(sql);
//
//			// SELECT文の結果をResultSetインスタンスに格納
//			ResultSet rs = ps.executeQuery();
//
//			// レコードが存在する間はループ処理でSELECT文で取得したカラムを取り出し、コンソールに出力
//			while (rs.next()) {
//				String emp_id = rs.getString("ID");
//				String emp_name = rs.getString("NAME");
//				System.out.println("No." + id + " 名前:" + name);
//			}
//		} catch (Exception e) {
//			e.printStackTrace();
//		} finally {
//			// データベースが接続されている場合
//			if (conn != null) {
//				try {
//					// 接続を切断
//					conn.close();
//				} catch (SQLException e) {
//					e.printStackTrace();
//				}
//			}
//		}
//	}
//}


```


```
public class sample1 {

	public static void main(String[] args) {
		Connection connection = null;
		try {
			// DBに接続
			connection = DBManager.getConnection();
		} catch (Exception e) {
			e.printStackTrace();
		} finally {
			// DBとの接続を切断
			DBManager.close(connection);
		}
	}
}
```

